# Microblog API 迁移规则书（MIGRATION_RULES）v1

| 项目 | 内容 |
|---|---|
| 文档版本 | v1（草案，待评审） |
| 日期 | 2026-12-03 |
| 基线 | `miguelgrinberg/microblog-api` @ `e250d7115b47010ff0e7051d5868485fff4e32fb`，Tag `baseline-flask` |
| 开发分支 | `feat/migrate-to-fastapi` |
| 目标栈 | FastAPI + Pydantic v2 + SQLAlchemy 2.0 + pytest + mypy `--strict`，Python 3.12 |
| 阶段 0 基线数据 | Python 3.12.10；原套件 44 用例全部通过（13.16 s）；分支覆盖率 100%（686 语句 / 394 分支）；flake8 零告警 |
| 配套文档 | `MIGRATION_PLAN.md`（分步迁移计划 v1） |

本文件是迁移实施与代码评审的**唯一规则来源**。每条规则带编号（如 `R-B01`），评审时按编号逐条核对；
规则与基线实际行为冲突时，以本文件"附录 A 契约快照"记录的真实响应为准，并在第 12 章"偏差记录"登记。

## 目录

1. 迁移目标与边界
2. 总体架构与目录/模块划分
3. 依赖与导入方式
4. SQLAlchemy 2.0 模型与会话管理
5. Pydantic v2 Schema 与校验
6. 鉴权、Cookie、OAuth2 与配置
7. 全局错误响应契约
8. 分页与接口参数边界处理
9. `mypy --strict` 门禁标准
10. `pytest` 门禁标准与测试规范
11. 其他工程关注点（邮件、CORS、文档、CLI、运行时、安全）
12. 偏差记录（随实施追加）
13. 评审清单
- 附录 A　基线契约快照（真实响应样本）
- 附录 B　配置项映射表（`config.py` → `fastapi_app/config.py`）
- 附录 C　Werkzeug HTTP 异常 `name` / `description` 对照表
- 附录 D　基线 44 用例 → 新测试文件映射表

## 1. 迁移目标与边界

### 1.1 目标栈

| 层 | 基线（Flask） | 目标（FastAPI） | 说明 |
|---|---|---|---|
| Web 框架 | Flask 3.0.3 + APIFairy 1.4.0 | FastAPI（≥ 0.111） | APIFairy 无对应物，用 FastAPI 原生 OpenAPI + `response_model` |
| 配置 | `config.py` + python-dotenv + `os.environ` | `pydantic-settings` v2 | 环境变量名保持不变（附录 B） |
| Schema | marshmallow 3.21 + flask-marshmallow + marshmallow-sqlalchemy | Pydantic v2 | 输入/输出模型拆分，见第 5 章 |
| ORM/会话 | Alchemical 1.0.2（封装 SQLAlchemy 2.0.31） | SQLAlchemy 2.0.31 原生 `DeclarativeBase` + `sessionmaker` | 版本与基线一致，共享 Alembic 迁移链 |
| 迁移 | Alembic 1.13.2（`alchemical.alembic.env`） | Alembic 1.13.2 标准环境 | 复用 `migrations/versions/` 的 5 个 revision（只读） |
| 鉴权 | Flask-HTTPAuth 4.8.0 + PyJWT 2.8.0 | FastAPI 依赖注入（`HTTPBasic`/`HTTPBearer` 思路）+ PyJWT 2.8.0 | 令牌格式与头部契约不变 |
| 密码哈希 | werkzeug 3.0.3 `generate_password_hash` | 同左（显式依赖 werkzeug 3.0.3） | 保证与现有数据哈希格式兼容 |
| 测试 | unittest.TestCase 风格 + Flask `test_client`，pytest 8.2.2 运行 | pytest 8.2.2 + `fastapi.testclient.TestClient`（httpx） | 44 用例逐一移植，见附录 D |
| 类型检查 | 无（flake8 仅风格） | mypy `--strict` | 禁止 `sqlalchemy.ext.mypy.plugin`，见第 9 章 |
| 运行时 | gunicorn WSGI（`microblog:app`） | uvicorn ASGI（`fastapi_app.main:app`） | 入口切换见计划"收尾批" |

### 1.2 行为目标（迁移正确性的定义）

- **R-B01 契约优先**：迁移以*外部可观察行为*等价为验收标准：路径、方法、状态码、响应 JSON 结构与字段名、
  错误体结构、`Set-Cookie`/`WWW-Authenticate` 语义、分页边界语义、时间字符串格式，均须与基线一致。
  附录 A 的样本即契约的最低覆盖集；实施时以契约测试固化。
- **R-B02 回归基线**：基线 44 用例（`tests/`）在 `.venv` 中必须持续全部通过（只读、不修改）；
  移植后的 `tests_fastapi/` 必须覆盖同一组场景（附录 D），并新增契约测试。
- **R-B03 增量并存**：迁移期间 Flask 与 FastAPI 两套代码并存于同一仓库，但互不导入、互不共享运行时状态；
  任一批次结束时仓库都可构建、可测试、可回退到上一批次。

### 1.3 目录边界与只读清单

- **R-B04 只读、禁止修改**：`api/**`、`tests/**`、`requirements.txt`、`requirements-dev.txt`、`pyproject.toml`、
  `tox.ini`、`alembic.ini`、`migrations/**`、`config.py`、`microblog.py`、`.flaskenv`、`.env.example`、
  `.github/workflows/tests.yml`、`Dockerfile`、`docker-compose.yml`、`Procfile`、`app.json`、`boot.sh`、`README.md`。
  这些文件只允许作为对照读取；如确需变更（例如入口切换），必须单独提请审批、单独提交，并在第 12 章登记。
- **R-B05 新增目录**：所有新代码只能落在 `fastapi_app/`（应用包）与 `tests_fastapi/`（测试包）两个顶层目录；
  根目录仅允许新增以下配置文件：`requirements-fastapi.txt`、`requirements-fastapi-dev.txt`（及其 `.in` 源文件）、
  `mypy.ini`、以及后续批次经批准新增的 `alembic-fastapi.ini` 与 `migrations_fastapi/`。
- **R-B06 禁止反向依赖**：`fastapi_app/**` 与 `tests_fastapi/**` 不得 `import api`、`import tests`、`import config`、
  `import microblog`。对照基线行为只能通过*运行*基线（`.venv` + `pytest tests/`）或阅读源码，不得通过代码复用。
- **R-B07 模板与静态资源**：`api/templates/reset.{txt,html}` 的内容可**复制**到 `fastapi_app/templates/`（保持字节一致），
  但不得从新包引用 `api/` 路径。
- **R-B08 Git 排除**：新虚拟环境目录 `.venv-fastapi/` 不在基线 `.gitignore` 内（基线只忽略 `.venv`），
  应写入本地 `.git/info/exclude`（非受控文件，不污染仓库）；后续若获准修改 `.gitignore`，再迁移为正式规则。
  同理处理 `.codely-cli/`（Codely CLI 在工作区生成的个人配置，与本迁移无关）。

### 1.4 依赖边界

- **R-B09 新依赖单独管理**：FastAPI 栈的依赖只能写入 `requirements-fastapi.txt`（运行时）与
  `requirements-fastapi-dev.txt`（开发/测试），由 `pip-compile` 从对应的 `.in` 文件生成并锁定版本；
  不得向基线 `requirements*.txt` 追加任何包。
- **R-B10 与基线共用的版本必须对齐**：`sqlalchemy==2.0.31`、`alembic==1.13.2`、`pyjwt==2.8.0`、
  `werkzeug==3.0.3`、`jinja2==3.1.4`、`click==8.1.7`、`faker==26.0.0`、`pytest==8.2.2`、`pytest-cov==5.0.0`、
  `flake8==7.1.0`。原因：共享同一 Alembic 迁移链与同一数据格式；避免两套环境出现行为差异。
- **R-B11 独立虚拟环境**：FastAPI 栈使用独立虚拟环境 `.venv-fastapi`（Python 3.12.10），
  与基线 `.venv` 隔离；禁止在 `.venv` 中安装 FastAPI 栈依赖，反之亦然。

### 1.5 非目标（v1 不做）

- 不新增功能、不修改任何 API 路径/方法/字段名、不"顺手"修复基线设计（例如 `WWW-Authenticate: Form`）。
- 不修改数据库结构、不新增 Alembic revision、不重写已有 revision。
- 不重写前端、不改部署文件（`Dockerfile`/`Procfile`/`app.json`/`boot.sh`），入口切换仅以运行手册与 ASGI 入口提供。
- 不引入异步 ORM、不切换到其他密码哈希算法、不替换 PyJWT。

### 1.6 术语

| 术语 | 含义 |
|---|---|
| 基线 | Tag `baseline-flask` 指向的 Flask 实现（`api/`、`tests/`） |
| 契约 | 外部可观察行为：路由、状态码、JSON 结构、Cookie、头部、时间格式、分页语义 |
| 契约测试 | 以附录 A 样本为断言对象、固定契约不漂移的测试（`tests_fastapi/test_contract.py`） |
| 偏差 | 新实现与基线行为有意不一致之处，须登记于第 12 章并说明理由与影响 |
| 批次 | `MIGRATION_PLAN.md` 定义的实施单元：试点 / A 批 / B 批 / 收尾批 |

## 2. 总体架构与目录/模块划分

### 2.1 目标目录结构（全部为新增文件）

```
fastapi_app/
├── __init__.py            # 仅包含 __version__；禁止创建应用实例（避免导入副作用）
├── main.py                # create_app() 工厂 + 模块级 app；lifespan、路由注册、异常处理器、中间件
├── config.py              # Settings(BaseSettings)，字段名 = 基线环境变量名（附录 B）
├── dates.py               # aware_utcnow() / naive_utcnow()（与 api/dates.py 字节一致）
├── db.py                  # Base(DeclarativeBase)、engine、SessionLocal、get_db()、make_engine()
├── models.py              # followers、Token、User、Post（SQLAlchemy 2.0 原生注解）
├── auth.py                # basic_auth / token_auth 依赖、get_current_user、DISABLE_AUTH 旁路
├── errors.py              # ApiError、错误体构造器、HTTPException/校验/IntegrityError/SQLAlchemyError 处理器
├── pagination.py          # PaginationParams 依赖、paginate()、Page[T] 响应模型、after 游标
├── email.py               # send_email()（后台任务 + smtplib + Jinja2）
├── oauth2.py              # OAuth2 provider 注册表、state 存取、provider HTTP 调用封装（可被测试替身覆盖）
├── schemas/
│   ├── __init__.py
│   ├── common.py          # Empty、Pagination、Page[T]、时间序列化器
│   ├── user.py            # UserIn / UserUpdateIn / UserOut
│   ├── post.py            # PostIn / PostUpdateIn / PostOut
│   └── token.py           # TokenIn / TokenOut / PasswordResetRequestIn / PasswordResetIn / OAuth2In
├── services/
│   ├── __init__.py
│   ├── tokens.py          # 签发/刷新/撤销/清理/重置令牌（显式 session 参数）
│   ├── users.py           # 注册/查询/更新/关注关系/唯一性校验
│   └── posts.py           # 发帖/查询/更新/删除/feed 查询
├── routers/
│   ├── __init__.py
│   ├── tokens.py          # /api/tokens*（7 个端点）
│   ├── users.py           # /api/users*、/api/me*（13 个端点）
│   └── posts.py           # /api/posts*、/api/users/<id>/posts、/api/feed（7 个端点）
├── templates/
│   ├── reset.txt          # 字节复制自 api/templates/reset.txt
│   └── reset.html         # 字节复制自 api/templates/reset.html
└── cli.py                 # click CLI：fake users/posts、db upgrade（收尾批）
tests_fastapi/
├── __init__.py
├── pytest.ini             # 仅作用于本套件（见 R-Q02）
├── conftest.py            # TestSettings / TestSettingsWithAuth、app、client、session fixtures
├── test_contract.py       # 附录 A 契约样本断言
├── test_tokens.py         ← tests/test_auth.py（13）+ tests/test_token_model.py（1）
├── test_users.py          ← tests/test_users.py（9）+ tests/test_user_model.py（6）
├── test_posts.py          ← tests/test_posts.py（5）+ tests/test_post_model.py（1）
└── test_pagination.py     ← tests/test_pagination.py（9）
根目录新增：requirements-fastapi.in / .txt、requirements-fastapi-dev.in / .txt、mypy.ini
收尾批新增（需在计划中确认）：alembic-fastapi.ini、migrations_fastapi/env.py、migrations_fastapi/script.py.mako
```

### 2.2 分层与职责

| 层 | 模块 | 允许依赖 | 禁止 |
|---|---|---|---|
| 配置 | `config.py` | pydantic-settings | 读取 Flask `config.py`；在导入时执行 I/O（读 `.env` 由 pydantic-settings 完成，允许） |
| 数据访问 | `db.py`、`models.py` | SQLAlchemy、werkzeug.security、pyjwt、`dates.py`、`config.py` | 使用 `current_app`、全局 `db.session`、在模型方法内开启/提交事务 |
| 业务服务 | `services/*` | `db.py`、`models.py`、`config.py`、`errors.py`、`email.py` | 直接处理 `Request`/`Response`；抛出 FastAPI `HTTPException` 以外的框架异常 |
| 表现层 | `routers/*`、`auth.py`、`pagination.py`、`errors.py`、`schemas/*`、`oauth2.py` | 服务层、FastAPI、Pydantic | 在路由函数内直接写 SQLAlchemy 查询（分页 `paginate()` 例外：接收服务层返回的 `Select`） |
| 入口 | `main.py`、`cli.py` | 以上所有 | 业务逻辑 |

- **R-A01 工厂模式**：`create_app(settings: Settings | None = None, *, providers: Mapping[str, OAuth2Provider] | None = None) -> FastAPI`；
  `settings=None` 时从 `get_settings()` 读取。测试通过传入 `TestSettings` 实例获得与基线 `TestConfig`/`TestConfigWithAuth`
  等价的运行时配置（取代基线"运行中修改 `app.config`"的做法）。
- **R-A02 无导入副作用**：`fastapi_app/__init__.py` 不得创建应用、引擎或读取环境；`main.py` 的模块级 `app = create_app()`
  仅供 `uvicorn fastapi_app.main:app` 使用，测试不得导入该实例。
- **R-A03 路由命名**：FastAPI `name=` 必须与基线端点名一致（`tokens.new/refresh/revoke/reset/password_reset/oauth2_authorize/oauth2_new`，
  `users.new/all/get/get_by_username/me/put/my_following/my_followers/is_followed/follow/unfollow/following/followers`，
  `posts.new/get/all/user_all/put/delete/feed`），供 `request.url_for()` 生成 `url`/`posts_url`（见 R-S08）。
- **R-A04 前缀**：`tokens`、`users`、`posts` 三个 router 均挂载 `prefix="/api"`，与基线蓝图 `url_prefix='/api'` 一致；
  `GET /` 返回 302 到 `/docs`（基线 `Location: /docs`）。
- **R-A05 OpenAPI 元数据**：`title=settings.APIFAIRY_TITLE`（默认 `Microblog API`）、`version=settings.APIFAIRY_VERSION`（默认 `1.0`），
  tags 顺序 `tokens`、`users`、`posts`（基线 `APIFAIRY_TAGS`）；`/docs` 为默认 Swagger UI，`DOCS_UI=elements` 时可切换
  elements UI（可选增强，非契约）。
- **R-A06 服务层显式会话**：所有数据库访问函数签名为 `def f(session: Session, ...)`；路由通过 `session: Session = Depends(get_db)`
  获取会话并传入。禁止任何形式的"当前会话"全局代理（这是 Alchemical/Flask-SQLAlchemy 的 `db.session` 模式，不迁移）。
- **R-A07 模型保持"纯"**：`models.py` 内只保留不触发会话的逻辑（密码哈希、令牌随机串生成、`avatar_url`、`has_password`、
  `followed_posts_select()` 的查询构造）；基线中依赖 `db.session`/`current_app` 的模型方法（`Token.clean`、`Token.from_jwt`、
  `User.verify_access_token`、`verify_refresh_token`、`revoke_all`、`follow/unfollow/is_following`、`verify_reset_token`、
  `access_token_jwt`）全部迁入 `services/`，并通过参数接收 `session`/`secret_key`/`durations`。
- **R-A08 邮件与外呼可替身**：`email.send_email()` 与 `oauth2` 的 provider HTTP 调用必须通过模块级函数或依赖暴露，
  以便测试用 `mock.patch` 或 `app.dependency_overrides` 替换；不得在函数内直接实例化网络客户端。
- **R-A09 时间来源单一**：所有 `now` 调用统一经 `dates.naive_utcnow()`；各使用方模块以 `from fastapi_app.dates import naive_utcnow`
  导入到本模块命名空间，测试按"使用方模块"打桩（例如 `mock.patch('fastapi_app.services.tokens.naive_utcnow')`）。
- **R-A10 同步实现**：v1 路由全部为 `def`（FastAPI 在线程池执行），SQLAlchemy 使用同步 `Session`；不引入 `async` 路由与异步驱动。
  理由：与基线语义一致、共享迁移链、降低 v1 风险；异步化列为后续可选优化。
- **R-A11 应用生命周期**：`lifespan` 中不执行 DDL；引擎在 `create_app()` 内按 `settings` 创建（测试需要每个 app 独立引擎）。
  `get_db()` 在 `finally` 中 `close()`，发生异常时先 `rollback()` 再关闭。
- **R-A12 测试基座**：`tests_fastapi/conftest.py` 提供 `app`、`client`、`session` fixtures；每个测试函数使用独立的
  内存 SQLite（`sqlite://` + `StaticPool` + `check_same_thread=False`，见 R-M07），`create_all()`/`drop_all()` 成对出现；
  预置用户 `test / test@example.com / foo`，与基线 `BaseTestCase.setUp` 一致。

## 3. 依赖与导入方式

### 3.1 依赖清单（锁定在 `requirements-fastapi*.txt`，版本由 pip-compile 生成）

| 包 | 版本策略 | 用途 | 备注 |
|---|---|---|---|
| `fastapi` | ≥ 0.111，锁定 | 框架 | 不使用 `python-multipart`（接口仅 JSON） |
| `uvicorn[standard]` | 最新稳定，锁定 | ASGI 服务器 | 仅运行时；测试用 `TestClient` 不依赖它 |
| `pydantic` | ≥ 2.7，锁定 | Schema/校验 | 与 fastapi 共解 |
| `pydantic-settings` | ≥ 2.2，锁定 | 配置 | 取代 python-dotenv + `os.environ` |
| `sqlalchemy` | **== 2.0.31** | ORM | 与基线一致（R-B10） |
| `alembic` | **== 1.13.2** | 迁移 | 与基线一致 |
| `pyjwt` | **== 2.8.0** | JWT | 与基线一致 |
| `werkzeug` | **== 3.0.3** | 仅 `werkzeug.security` 密码哈希 | 哈希格式兼容；不得使用其 HTTP 层 |
| `jinja2` | **== 3.1.4** | 邮件模板 | 与基线一致 |
| `click` | **== 8.1.7** | CLI | 收尾批使用 |
| `faker` | **== 26.0.0** | `fake users/posts` | 收尾批使用 |
| `itsdangerous` | 锁定 | `SessionMiddleware` 签名 | 取代 Flask `session`（OAuth2 state） |
| `email-validator` | 锁定 | `EmailStr` 校验 | 若评审决定自写正则以复刻 marshmallow 语义，则移除并登记偏差 |
| `httpx` | 锁定 | `TestClient` 底层 | 开发依赖 |
| `pytest` / `pytest-cov` / `flake8` | **== 8.2.2 / 5.0.0 / 7.1.0** | 测试与门禁 | 与基线一致 |
| `mypy` | ≥ 1.10，锁定 | 类型门禁 | 开发依赖 |

- **R-D01 导入风格**：包内一律使用绝对导入 `from fastapi_app.services.tokens import issue_tokens`；禁止相对导入与 `import *`。
- **R-D02 现代类型语法**：使用 `list[int]`、`dict[str, Any]`、`X | None`、`Annotated[...]`；禁止 `typing.List/Dict/Optional`。
  目标 Python 3.12，但不得使用 3.12 独有语法（保持 ≥ 3.10 可解析，便于未来 CI 矩阵）。
- **R-D03 禁止引入 `sqlalchemy.ext.mypy.plugin`**：该插件是 SQLAlchemy 1.4 时代的过渡方案，已废弃，与 2.0 原生类型不兼容。
  本项目的类型来源是 `Mapped[]` / `mapped_column()` / `WriteOnlyMapped` 的原生注解，`mypy.ini` 中 `plugins =` 必须为空。
- **R-D04 第三方导入必须类型完整**：优先选择自带 `py.typed` 的库；若缺失，添加对应 `types-*` 存根包；
  仅在无存根可用时，允许在 `mypy.ini` 中按模块开启 `ignore_missing_imports`，并须在 PR 描述中说明（R-T06）。
- **R-D05 升级流程**：任何依赖升级只能通过修改 `.in` 并重新 `pip-compile` 完成；共用依赖（R-B10）的升级须与基线同步评估。

## 4. SQLAlchemy 2.0 模型与会话管理

### 4.1 声明基类与模型（R-M01 ～ R-M06）

- **R-M01 基类**：`class Base(DeclarativeBase): pass`（`db.py`）。禁止 `db.Model` 式动态基类，禁止 Alchemical `Model`。
- **R-M02 表结构逐列对齐基线**（名称、类型、长度、索引、唯一、可空、外键必须完全一致）：

| 模型 | 列（类型 / 约束） | 基线来源 |
|---|---|---|
| `followers`（`sa.Table`） | `follower_id: FK(users.id) PK`、`followed_id: FK(users.id) PK` | `api/models.py::followers` |
| `Token`（`tokens`） | `id` PK；`access_token: String(64) index`；`access_expiration: datetime`；`refresh_token: String(64) index`；`refresh_expiration: datetime`；`user_id: FK(users.id) index` | `Token` |
| `User`（`users`） | `id` PK；`username: String(64) index unique`；`email: String(120) index unique`；`password_hash: String(256) nullable`；`about_me: String(140) nullable`；`first_seen: datetime default=naive_utcnow`；`last_seen: datetime default=naive_utcnow` | `User` |
| `Post`（`posts`） | `id` PK；`text: String(280)`；`timestamp: datetime index default=naive_utcnow`；`user_id: FK(users.id) index` | `Post` |

- **R-M03 注解方式**：统一使用 `Mapped[int] = mapped_column(primary_key=True)`、`Mapped[str | None] = mapped_column(sa.String(140))`；
  可空列必须写成 `Mapped[X | None]`（不得用 `Optional`），以便 mypy 在严格模式下推断正确。
- **R-M04 关系**：保持基线的写法与方向——`User.tokens/posts/following/followers` 为 `WriteOnlyMapped[list[Token]]` 等
  （`so.WriteOnlyMapped` 的 2.0 原生写法 `WriteOnlyMapped[list["Token"]]`），`Token.user`、`Post.author` 为 `Mapped[User]`，
  `back_populates` 成对出现；`following`/`followers` 的 `primaryjoin/secondaryjoin` 与基线一致。
- **R-M05 查询构造替换表**：

| 基线（Alchemical） | 目标（SQLAlchemy 2.0 原生） |
|---|---|
| `User.select()`（类方法） | `select(User)` |
| `user.following.select()` | `select(user.following)`（`WriteOnlyMapped` 的 `.select()` 是 2.0 原生 API，保留） |
| `Token.delete()` | `sa.delete(Token)` |
| `db.session.scalar(...)` / `db.session.scalars(...).all()` | `session.scalar(...)` / `session.scalars(...).all()`（显式 `session`） |
| `db.session.get(User, id)` | `session.get(User, id)` |
| `followers.insert().values(...)` / `followers.delete().where(...)` | 不变 |

- **R-M06 `Updateable`**：保留为 `class Updateable: def update_from(self, data: Mapping[str, object]) -> None`，内部逐键 `setattr`；
  基线方法名 `update()` 与 SQLAlchemy `Query.update` 无冲突，但为避免语义混淆统一改名并在偏差记录登记（纯内部重命名，不影响契约）。

### 4.2 引擎与会话（R-M07 ～ R-M11）

- **R-M07 引擎构造**：`make_engine(settings) -> Engine`：`create_engine(settings.DATABASE_URL, echo=settings.SQL_ECHO,
  pool_pre_ping=True)`；当 URL 以 `sqlite` 开头时追加 `connect_args={"check_same_thread": False}`；
  当 URL 为内存库（`sqlite://` 或 `sqlite:///:memory:`）时**必须**使用 `poolclass=StaticPool`，否则线程池下的每个线程会得到独立的空库
  （基线 Flask 在单线程测试客户端下不暴露此问题，FastAPI 的同步路由在线程池执行，必须显式处理）。
- **R-M08 会话工厂**：`sessionmaker(bind=engine, expire_on_commit=False, autoflush=False)`；
  `get_db()` 为生成器依赖：`yield session`；异常时 `session.rollback()`；`finally` 中 `session.close()`。
- **R-M09 提交语义对齐基线**：每个写操作端点在服务函数末尾恰好 `commit()` 一次（对应基线路由末尾的 `db.session.commit()`）；
  `verify_access_token` 在 `ping()` 后 `commit()`；`DISABLE_AUTH` 旁路只 `ping()` **不提交**（基线行为：该修改随会话关闭被丢弃）；
  读端点不提交。禁止依赖"请求结束自动提交"。
- **R-M10 时间存储**：数据库列存 **naive UTC**（`naive_utcnow()`），与基线数据及 5 个 Alembic revision 兼容；列类型为无时区 `datetime`。
  作为查询参数传入的 `after` 若带时区（例如 `...Z`），必须先 `astimezone(timezone.utc).replace(tzinfo=None)` 再用于比较，
  不得把 aware datetime 直接传给无时区列（SQLite 会静默丢弃 tzinfo，PostgreSQL 会报错）。
- **R-M11 密码与令牌**：密码哈希继续使用 `werkzeug.security.generate_password_hash/check_password_hash`（格式兼容现有数据）；
  `User.password` 保持只写属性（读取抛 `AttributeError('password is not readable attribute')`，基线 `test_password_hashing` 依赖此行为）；
  JWT 继续为 `jwt.encode({'token': access_token}, secret, algorithm='HS256')` 与 `jwt.decode(..., algorithms=['HS256'])`，
  捕获 `jwt.PyJWTError` 返回 `None`。`SECRET_KEY` 通过参数传入服务函数，禁止读取 `current_app`。

### 4.3 Alembic 迁移链复用（R-M12 ～ R-M13，收尾批实施）

- **R-M12 复用而非重写**：`migrations/versions/` 的 5 个 revision（`8388415d2247 → 500d744d2668 → bb11e7501d31 → c83a60d7583b → 5adf634a5e8b`）
  保持只读。新增 `alembic-fastapi.ini`：`script_location = migrations_fastapi`、`version_locations = %(here)s/migrations/versions`、
  `prepend_sys_path = .`；新增 `migrations_fastapi/env.py`（标准 online/offline，`target_metadata = Base.metadata`，
  `context.configure(..., render_as_batch=True, compare_type=True)`）与 `script.py.mako`。v1 不新增 revision。
- **R-M13 元数据一致性门禁**：契约测试固定断言 `Base.metadata.tables` 恰为 `{followers, posts, tokens, users}`，
  且各表主键/唯一/外键/索引名与 4.1 表格一致；该断言不得通过导入 `api` 获得期望值（R-B06），期望值以字面量冻结在测试中。

## 5. Pydantic v2 Schema 与校验

### 5.1 模型拆分与配置（R-S01 ～ R-S04）

- **R-S01 输入/输出分离**：每个资源按用途拆分，禁止一个模型兼任输入与输出（基线 marshmallow 用 `load_only/dump_only` 混放）：

| 资源 | 输入模型（In） | 更新模型（UpdateIn） | 输出模型（Out） |
|---|---|---|---|
| User | `UserIn`：username, email, password | `UserUpdateIn`：username?, email?, password?, old_password?, about_me? | `UserOut`：id, username, email, about_me, first_seen, last_seen, has_password, avatar_url, url, posts_url（**不含 password**） |
| Post | `PostIn`：text | `PostUpdateIn`：text? | `PostOut`：id, text, timestamp, author: `UserOut`, url |
| Token | `TokenIn`：access_token, refresh_token? | — | `TokenOut`：access_token: str, refresh_token: str \| None（基线在仅 Cookie 模式下输出 `null`） |
| 密码重置 | `PasswordResetRequestIn`：email；`PasswordResetIn`：token, new_password | — | 无（204） |
| OAuth2 | `OAuth2In`：code, state | — | `TokenOut` / 302 |

- **R-S02 模型配置**：输入模型 `model_config = ConfigDict(extra="forbid")`（marshmallow 默认 `unknown=RAISE`，多余字段报
  `Unknown field.`）；输出模型 `model_config = ConfigDict(from_attributes=True)`（直接从 ORM 对象读取属性/属性方法）。
- **R-S03 字段约束与错误消息逐字对齐**（消息文本属于契约，见附录 A；Pydantic 原生消息经 `errors.py` 的映射层转换为下表文本）：

| 字段 | 约束 | 基线消息（marshmallow 原文） |
|---|---|---|
| `username` | `str`，`min_length=3, max_length=64`，必填 | `Length must be between 3 and 64.`；必填缺失：`Missing data for required field.` |
| `username` 首字符 | `value[0].isalpha()` | `Username must start with a letter` |
| `username` 唯一 | 服务层校验（R-S11） | `Use a different username.` |
| `email` | `str`/`EmailStr`，`max_length=120`，必填 | `Longer than maximum length 120.`；`Not a valid email address.`；唯一：`Use a different email.` |
| `password` | 仅输入，`min_length=3`，必填 | `Shorter than minimum length 3.` |
| `about_me` | `str \| None`，`max_length=140` | `Longer than maximum length 140.` |
| `old_password` | 仅 `UserUpdateIn`，可选，`min_length=3` | `Shorter than minimum length 3.`；校验失败：`Password is incorrect` |
| `text` | `str`，`min_length=1, max_length=280`，必填 | `Length must be between 1 and 280.` |
| `token` / `code` / `state` / `new_password` | 必填；`new_password min_length=3` | `Missing data for required field.`；`Shorter than minimum length 3.` |
| 任意未知字段 | `extra="forbid"` | `Unknown field.` |
| 类型错误（如 `limit=abc`） | 解析失败 | `Not a valid integer.`（整型）；其他类型按 marshmallow 文案映射 |

- **R-S04 校验顺序与错误聚合**：同一请求内多个字段的错误必须**全部**返回（基线 `errors.json` 含多个键，见附录 A 样本 2）；
  同一字段按"类型/长度 → 业务校验（首字母、唯一性、旧密码）"顺序，前一类失败时不再执行后一类（与 marshmallow 一致：
  字段级校验失败时 `validates` 钩子不执行）。

### 5.2 输出模型中的派生字段（R-S05 ～ R-S09）

- **R-S05 派生字段来源**：`has_password`（`password_hash is not None`）、`avatar_url`（md5 gravatar，基线算法不变）保留为模型属性，
  由 `from_attributes` 读取；`url`、`posts_url` 为**表现层派生字段**，不在模型上实现（见 R-S06）。
- **R-S06 `url` / `posts_url` 为相对路径**（基线响应实测：`"/api/users/1"`、`"/api/users/1/posts"`；绝对 URL 仅出现在无请求上下文的
  模型属性中，且基线模型测试依赖 `SERVER_NAME`）。实现：路由通过 `request.url_for("users:get", user_id=...).path` 等生成，
  以 `context={"request": request}` 传入 `Model.model_validate(...)`，由 `model_validator(mode="wrap")` 填充 `url`/`posts_url`
  （嵌套 `author: UserOut` 共用同一 context）。基线 `User.url`/`Post.url` 模型属性**不迁移**（偏差 D-01）。
- **R-S07 嵌套与 `include_fk`**：基线 `PostSchema` 含 `author` 嵌套用户（`include_fk=True` 不输出 `user_id`），`PostOut` 同样
  **不输出** `user_id`，仅输出 `author`。
- **R-S08 时间序列化格式**：所有输出时间为 naive-UTC 的 `datetime.isoformat()` 后追加 `Z`，微秒非零时保留 6 位：
  `2026-12-03T08:41:24.978228Z`；微秒为零时省略：`2026-12-03T08:41:24Z`。Pydantic v2 默认序列化不满足此格式（naive 值不带 `Z`），
  必须用 `WrapSerializer`/`field_serializer` 自定义，并在契约测试中固定两种样本。`after` 查询参数解析规则见 R-M10/R-P04。
- **R-S09 密码永不输出**：任何 Out 模型不得含 `password`/`password_hash`/`old_password` 字段（基线测试 `assert 'password' not in rv.json`）。

### 5.3 更新语义与业务校验（R-S10 ～ R-S12）

- **R-S10 更新模型语义**：`UserUpdateIn`/`PostUpdateIn` 全字段可选，服务层使用 `model_dump(exclude_unset=True)`（等价 marshmallow
  `partial=True`），仅对请求中**出现**的键执行 `update_from()`；`about_me: None` 显式传入时允许置空（基线行为）。
- **R-S11 唯一性校验移入服务层**：`services/users.py::assert_unique(session, *, username, email, current_user)`：
  对 `username` 与 `email` 分别执行"与当前用户不同且已存在 → 冲突"；`POST /api/users` 时 `current_user=None`，
  `PUT /api/me` 时为鉴权用户。冲突以 `Validation Error`（400）返回，`errors.json.<field>` 为 R-S03 消息。
  数据库唯一约束仍是最后一道防线，命中时按 R-E06 返回 `Database integrity error`（400）。
  基线瑕疵不复制：Flask 测试客户端在外层已 push 应用上下文时 `g` 会跨请求泄漏，可能令 `current_user()` 残留并跳过校验（偏差 D-02）。
- **R-S12 `PUT /api/me` 的密码规则**：若 `password` 在请求中且（`old_password` 不在请求中 **或** `verify_password(old_password)` 为假）
  → 由路由层判定：缺 `old_password` → `abort(400)`（`Bad Request` 体）；`old_password` 错误 → 校验错误
  `errors.json.old_password = ["Password is incorrect"]`（基线 `validate_old_password` 的消息与顺序见 R-S04）。

## 6. 鉴权、Cookie、OAuth2 与配置

### 6.1 鉴权依赖（R-U01 ～ R-U03）

- **R-U01 Basic 鉴权（仅 `POST /api/tokens`）**：解析 `Authorization: Basic`，依次以 `username`、再以 `email` 查找用户并
  `verify_password`；任一失败返回 401：错误体见第 7 章，且**必须**带 `WWW-Authenticate: Form`（基线自定义值，逐字保留，不"修复"）。
  不得直接使用 FastAPI `HTTPBasic()` 的默认 401（其头部为 `Basic`、体为 `{"detail": ...}`）；可用 `HTTPBasic(auto_error=False)` 只做凭据解析，
  失败路径由本项目 `errors.py` 抛出 `AuthError`。
- **R-U02 Bearer 鉴权（其余受保护端点）**：读取 `Authorization: Bearer <jwt>`；`DISABLE_AUTH=True` 时直接 `session.get(User, 1)` 并
  `ping()`（不提交，见 R-M09），不校验令牌；否则 `services.tokens.verify_access_token(session, jwt, secret_key=...)`；
  失败/缺失/格式错误一律 401，头部 `WWW-Authenticate: Bearer realm="Authentication Required"`（Flask-HTTPAuth 默认值，逐字保留）。
- **R-U03 依赖签名**：路由使用 `user: Annotated[User, Depends(get_current_user)]`；禁止在 schema/服务层通过全局对象获取当前用户
  （基线 `token_auth.current_user()` 在 schema 校验器中被调用，迁移后由路由显式传入 `current_user`，见 R-S11）。

### 6.2 令牌生命周期（R-U04 ～ R-U07，`services/tokens.py`）

- **R-U04 签发与存储**：`access_token`/`refresh_token` 为 `secrets.token_urlsafe()`；`access_expiration = now + ACCESS_TOKEN_MINUTES`、
  `refresh_expiration = now + REFRESH_TOKEN_DAYS`（naive UTC）；JWT 仅包装 `{"token": access_token}`（HS256）。
  `expire(delay=None)`：默认延迟 5 秒（`TESTING=True` 时为 0）。`clean_expired_tokens(session)` 删除 `refresh_expiration < now - 1 天` 的令牌。
- **R-U05 刷新语义**：`verify_refresh_token(session, refresh_token, access_token_jwt)`：JWT 解析到令牌且 `refresh_token` 相等且未过期 → 返回令牌；
  若已过期 → 该用户 `revoke_all`（删除其全部令牌）并提交，返回 `None`（基线"重用即撤销全部"的安全策略，必须保留）。
  刷新流程：旧令牌 `expire()` → 签发新令牌 → `add_all` → 提交 → `token_response(new)`。
- **R-U06 撤销**：`DELETE /api/tokens`：从原始 `Authorization` 头取 JWT → `Token.from_jwt` → `expire()` → 提交 → 204。
- **R-U07 密码重置**：`generate_reset_token(user)` = `jwt.encode({"exp": time() + RESET_TOKEN_MINUTES*60, "reset_email": email})`；
  `verify_reset_token(session, token)` 解码失败返回 `None`，否则按 `reset_email` 查用户。`POST /api/tokens/reset` 无论用户是否存在均返回 204；
  存在时调用 `send_email(email, 'Reset Your Password', 'reset', username=..., token=..., url=PASSWORD_RESET_URL + '?token=' + token)`
  （**位置参数与关键字参数必须与基线一致**，基线测试用 `call_args` 断言）。`PUT /api/tokens/reset`：无效令牌 → 400（`Bad Request` 体），
  否则设置新密码、提交、204。

### 6.3 Cookie 与响应头（R-U08）

- **R-U08 `token_response()`**：状态 200；JSON 体 `{"access_token": <jwt>, "refresh_token": <refresh_token 或 null>}`，
  `refresh_token` 仅在 `REFRESH_TOKEN_IN_BODY=True` 时输出；`REFRESH_TOKEN_IN_COOKIE=True` 时设置 Cookie：
  `name="refresh_token"`，`Path=/api/tokens`，`Secure = not DEBUG`，`HttpOnly`，
  `SameSite = ("none" if not DEBUG else "lax") if USE_CORS else "strict"`（基线 `dump_cookie` 的取值逻辑，逐字保留）。
  Cookie 属性的顺序与大小写不构成契约（基线测试仅断言 `Set-Cookie` 以 `refresh_token=` 开头）；
  但 `Secure` 语义要求测试**手动**以 `Cookie:` 头回传（基线即如此，httpx 的 cookie jar 不会在 http 下回传 Secure Cookie）。

### 6.4 OAuth2（R-U09 ～ R-U11，`oauth2.py` + `routers/tokens.py`）

- **R-U09 provider 注册表**：`OAuth2Provider(name, client_id, client_secret, authorize_url, access_token_url, get_user_url,
  get_user_email: Callable[[Mapping[str, Any]], str], scopes: list[str])`；`google`/`github` 的静态 URL、scope 与 `get_user_email`
  逻辑照搬 `config.py`（`client_id/secret` 来自 Settings）。测试通过 `create_app(settings, providers={...})` 注入假 provider `foo`
  （基线 `TestConfigWithAuth.OAUTH2_PROVIDERS`）。
- **R-U10 授权跳转**：`GET /api/tokens/oauth2/{provider}`：未知 provider → 404；生成 `state = secrets.token_urlsafe(16)` 写入
  `request.session["oauth2_state"]`；查询串必须用 `urllib.parse.urlencode`（quote_plus）构造：
  `client_id, redirect_uri=OAUTH2_REDIRECT_URI.format(provider=...), response_type=code, scope=" ".join(scopes), state`；
  返回 302，`Location = authorize_url + "?" + qs`（基线测试逐项解析该 Location，编码方式不可改用 httpx 的 `params=`）。
- **R-U11 授权回调**：`POST /api/tokens/oauth2/{provider}`（`OAuth2In`）：未知 provider → 404；`state` 与会话不一致 → 401；
  `exchange_code()` 以 `data={client_id, client_secret, code, grant_type="authorization_code", redirect_uri}`、
  `headers={"Accept": "application/json"}` POST `access_token_url`，非 200 或无 `access_token` → 401；
  `fetch_user()` 以 `Authorization: Bearer <token>`、`Accept: application/json` GET `get_user_url`，非 200 → 401；
  `email = get_user_email(json)`；用户不存在则创建 `User(email=email, username=email.split("@")[0])`（无密码）；
  签发令牌 → `clean_expired_tokens` → 提交 → `token_response`。外呼封装在 `oauth2.py` 的两个模块级函数中（httpx 同步客户端），
  测试以 `mock.patch` 替换并断言请求形状。
- **R-U12 会话中间件**：`SessionMiddleware(secret_key=settings.SECRET_KEY)`（itsdangerous 签名 Cookie，取代 Flask `session`），
  仅用于 `oauth2_state`；Cookie 名/过期策略不构成契约。

### 6.5 配置（R-U13 ～ R-U15）

- **R-U13 `Settings(BaseSettings)`**：字段名与环境变量名相同、全大写（附录 B 给出与 `config.py` 的逐项映射与默认值）；
  `model_config = SettingsConfigDict(env_file=".env", extra="ignore")`。默认值必须与 `config.py` 完全一致，包括
  `SECRET_KEY="top-secret!"`、`USE_CORS=True`、`REFRESH_TOKEN_IN_COOKIE=True`、`REFRESH_TOKEN_IN_BODY=False`、`DOCS_UI="elements"`。
  布尔解析：pydantic 接受 `true/false/1/0/yes/no/on/off`，为基线 `as_bool`（`true/yes/on/1`）的超集，可接受。
- **R-U14 运行时覆盖**：测试不得"修改运行中的配置"，而是构造 `TestSettings(...)`/`TestSettingsWithAuth(...)` 传入 `create_app()`；
  等价关系：`TestConfig` → `TESTING=True, DISABLE_AUTH=True, DATABASE_URL="sqlite://", SERVER_NAME 丢弃（FastAPI 用 TestClient base_url）`；
  `TestConfigWithAuth` → 另加 `REFRESH_TOKEN_IN_BODY=True` 与假 provider `foo`。
- **R-U15 `OAUTH2_PROVIDERS` 的处理**：基线把含 lambda 的字典放在配置类中；pydantic-settings 不能从环境解析 callable，
  因此 provider 表在 `oauth2.py` 以代码定义，仅 `client_id/client_secret` 取自 Settings（R-U09）。

## 7. 全局错误响应契约

### 7.1 错误体结构（R-E01）

所有错误响应 `Content-Type: application/json`，体为：

```json
{"code": <int>, "message": "<str>", "description": "<str>"}
```

- **R-E01 统一结构**：所有错误响应 `Content-Type: application/json`，体为上述三键对象，`code` 必须等于 HTTP 状态码；
  校验类错误额外带 `"errors"`（见 7.3）。键顺序不构成契约（基线 Flask `sort_keys=True` 按字母序输出）。

### 7.2 HTTP 错误映射（R-E02 ～ R-E04）

- **R-E02 统一入口**：业务代码只抛 `ApiError(status_code, description=None, headers=None)`（`errors.py`），
  处理器按附录 C 填充 `message`/`description`；同时拦截 FastAPI/Starlette 自身抛出的 `HTTPException`（路由 405、未匹配等），
  保证不会出现框架默认的 `{"detail": ...}` 体。实测基线文本（必须逐字一致）：

| 状态 | `message` | `description` |
|---|---|---|
| 400 | `Bad Request` | `The browser (or proxy) sent a request that this server could not understand.` |
| 401 | `Unauthorized` | `The server could not verify that you are authorized to access the URL requested. You either supplied the wrong credentials (e.g., a bad password), or your browser doesn't understand how to supply the credentials required.` |
| 403 | `Forbidden` | `You don't have the permission to access the requested resource. It is either read-protected or not readable by the server.` |
| 404 | `Not Found` | `The requested URL was not found on the server. If you entered the URL manually please check your spelling and try again.` |
| 405 | `Method Not Allowed` | `The method is not allowed for the requested URL.` |
| 409 | `Conflict` | `A conflict happened while processing the request. The resource might have been modified while the request was being processed.` |
| 500 | `Internal Server Error` | 见 R-E06 |

- **R-E03 鉴权头**：401 由鉴权依赖抛出时，`AuthError` 携带固定头部：Basic → `WWW-Authenticate: Form`；Bearer →
  `WWW-Authenticate: Bearer realm="Authentication Required"`。其他 401（如刷新令牌失败走 `abort(401)`）不带该头部（基线 `abort(401)` 路径无头）。
- **R-E04 端点级状态码清单**：201（`POST /users`、`POST /posts`）；204（`DELETE /tokens`、`POST|PUT /tokens/reset`、
  `GET|POST|DELETE /me/following/{id}`、`DELETE /posts/{id}`）；302（`GET /tokens/oauth2/{provider}`）；
  400（参数/业务/校验/完整性）；401；403（`PUT|DELETE /posts/{id}` 非作者）；404；409（重复关注/取关）。

### 7.3 校验错误契约（R-E05 ～ R-E07）

- **R-E05 结构**：`"errors"` 为**按位置嵌套的字典**，位置键为 `"json"`（请求体）或 `"query"`（查询串）；字段键下为消息列表；
  模型级错误放在 `"_schema"`。实测样本（附录 A 样本 1～4）：

```
{"json": {"username": ["Username must start with a letter"]}}
{"json": {"email": ["Not a valid email address."], "password": ["Shorter than minimum length 3."], "username": ["Length must be between 3 and 64."]}}
{"query": {"limit": ["Not a valid integer."]}}
{"query": {"_schema": ["Cannot specify both offset and after"]}}
```

  请求体非 JSON（或为空）时，基线把它当作空字典，返回各必填字段的 `Missing data for required field.`（样本 4），
  v1 必须复刻（不得返回 4xx "无法解析" 之类的其他结构）。
- **R-E06 消息映射层**：`errors.py` 提供 `map_validation_error(exc: RequestValidationError) -> dict[str, Any]`：
  将 Pydantic 的 `loc`（`("body", field)` → `"json"`；`("query", name)` → `"query"`）与 `type/ctx` 映射为 R-S03 的 marshmallow 文案；
  同一字段保留全部消息，多字段全部返回。路径参数校验失败不产生 400，而是按路由语义返回 404（`{user_id:int}` 转换器保证，见 R-P08）。
  每条映射都必须有对应契约测试（样本 + 边界）。
- **R-E07 禁止泄漏框架默认体**：契约测试断言所有 4xx/5xx 响应中不存在 `"detail"` 键，且 `code == HTTP 状态码`。

### 7.4 数据库与未处理异常（R-E08 ～ R-E09）

- **R-E08 `IntegrityError`** → 400 `{"code": 400, "message": "Database integrity error", "description": str(error.orig)}`
  （实测样本：`UNIQUE constraint failed: users.username`）；`SQLAlchemyError` → 500 `Internal Server Error`，
  `description` 在 `DEBUG=True` 时为 `str(error)`，否则为附录 C 的 500 文本。处理器触发前 `get_db()` 已执行 `rollback()`（R-M08）。
- **R-E09 未处理异常**：基线返回 Flask 的 HTML 500（非契约、无测试覆盖）；v1 返回 JSON 500（附录 C 文本），登记为偏差 D-03。

### 7.5 非错误特殊响应（R-E10）

- **R-E10**：204 响应不得带响应体（`Response(status_code=204)`，`response_model=None`）；`GET /` 与 OAuth2 授权跳转为 302
  （`RedirectResponse(url, status_code=302)`，FastAPI 默认 307 必须显式覆盖；`Location` 为相对路径 `/docs` 或 provider 授权 URL）。

## 8. 分页与接口参数边界处理

### 8.1 参数定义与默认值（R-P01 ～ R-P03）

- **R-P01 分页端点与排序**（共 7 个，`max_limit=25` 全部相同）：

| 端点 | `order_by` / 方向 | `after` 类型 |
|---|---|---|
| `GET /api/users` | 无显式排序（按主键自然顺序） | 不可用（`StringPaginationSchema`，但无 `order_by` 时 `after` 触发 `abort(400)`，基线 `# pragma: no cover` 分支） |
| `GET /api/me/following`、`/api/me/followers`、`/api/users/{id}/following`、`/api/users/{id}/followers` | `User.username` 升序 | 字符串（用户名） |
| `GET /api/posts`、`/api/users/{id}/posts`、`/api/feed` | `Post.timestamp` 降序 | ISO 8601 日期时间（含 `Z`/偏移），规范化为 naive UTC（R-M10） |

- **R-P02 边界规则（逐条对齐基线 `paginated_response`）**：
  `limit` 缺省 → `max_limit`；`limit > max_limit` → **静默截断为 25**（不报错）；`limit <= 0` → 400 `Bad Request`；
  `offset` 缺省 → 0；`offset < 0` → 400；`total > 0` 且 `offset >= total` → 400（`total == 0` 时任意 offset 不报错）；
  `offset` 与 `after` 同时出现 → 400 校验错误 `{"query": {"_schema": ["Cannot specify both offset and after"]}}`；
  `limit`/`offset` 非整数 → 400 校验错误 `{"query": {"limit": ["Not a valid integer."]}}`；
  `after` 在 posts 类端点解析失败 → 400 校验错误 `{"query": {"after": ["Not a valid datetime."]}}`。
- **R-P03 游标语义**（升序：`order_by > after` 为取数条件、`order_by <= after` 为偏移计数条件；降序取反）：
  `offset` 由偏移条件的 `count` 子查询反推；`total` 为基础查询总数；`count = len(data)`；`limit` 为截断后的实际值。
  响应 `pagination` 四字段为整数，顺序不影响契约。

### 8.2 实现与路由匹配（R-P04 ～ R-P07）

- **R-P04 依赖式参数**：`PaginationParams` 依赖声明 `limit: int | None = Query(None)`、`offset: int | None = Query(None)`、
  `after: str | None = Query(None)`；**不得**用 `Query(ge=1)` 之类让 FastAPI 直接产生 422，边界判断由 `paginate()` 执行并以第 7 章契约报错。
- **R-P05 服务层返回 `Select`**：服务函数只构造 `Select[T]`（如 `select(Post)`、`user.following.select()`、
  `followed_posts_select()`），路由调用 `paginate(session, stmt, order_by=..., order_direction=..., params=params, max_limit=25)`；
  `paginate()` 使用 `TypeVar` + `Sequence[T]` 完整注解，`mypy --strict` 必须通过。
- **R-P06 响应模型**：`Page[T]`（`data: list[T]`，`pagination: Pagination`），路由 `response_model=Page[PostOut]` / `Page[UserOut]`；
  `after` 游标的取数/计数条件与基线逐行对应，`test_pagination.py` 的 9 个用例必须原样通过。
- **R-P07 未知查询参数**：基线 webargs 对分页 schema 的 `dump_only` 字段（`count`/`total`）会报 `Unknown field.`，未受测试覆盖；
  v1 采用 FastAPI 默认"忽略未知查询参数"，登记为偏差 D-04（非契约）。
- **R-P08 路径参数转换器**：所有整数路径参数使用 Starlette 转换器写法 `{user_id:int}`、`{post_id:int}`（正则 `[0-9]+`），
  且 `GET /api/users/{user_id:int}` 必须注册在 `GET /api/users/{username}` **之前**；这样 `/api/users/abc`、`/api/users/1.5`、
  `/api/users/-1` 都会落到 username 路由并按基线语义返回 404（Flask `<int:id>` 不匹配时同理）。

## 9. `mypy --strict` 门禁标准

### 9.1 配置（R-T01）

- **R-T01 `mypy.ini`**（根目录新增，基线无此文件）：

```ini
[mypy]
python_version = 3.12
files = fastapi_app, tests_fastapi
plugins =
strict = True
warn_unreachable = True
show_error_codes = True
pretty = True
ignore_missing_imports = False

[mypy-migrations_fastapi.*]
strict = False
check_untyped_defs = True
```

  `plugins =` 必须为空（R-D03：禁止 `sqlalchemy.ext.mypy.plugin`）。`migrations_fastapi/` 依赖 Alembic 的动态 `context` 对象，
  允许降级为 `check_untyped_defs`，其余目录一律 `strict`。

### 9.2 类型规则（R-T02 ～ R-T06）

- **R-T02 注解完整**：所有函数/方法（含测试、fixture、CLI 命令）必须有参数与返回值注解；禁止隐式 `Any` 回传值
  （`dict`/`list` 裸泛型在 `disallow_any_generics` 下会报错，必须写成 `dict[str, Any]` 等）。
- **R-T03 SQLAlchemy 原生类型**：模型列使用 `Mapped[T]`/`Mapped[T | None]`，集合使用 `WriteOnlyMapped[list["Token"]]`，
  多对一使用 `Mapped["User"]`；查询只用 2.0 风格 `select()`/`session.scalars()`/`session.get()`，禁止 `Query` legacy API
  （`session.query(...)`）、禁止 `declarative_base()` 旧函数、禁止 `db.Model`。`paginate()` 对 `Select[tuple[T]]` 使用 `TypeVar` 注解。
- **R-T04 Pydantic v2**：validator 签名使用 `Self`/`ValidationInfo`/`ModelWrapValidatorHandler[Self]`；serializer 使用
  `SerializationInfo`；动态模型用 `TypeAdapter`。禁止 `@validator`/`@root_validator`（v1 API）。
- **R-T05 FastAPI/Starlette**：依赖使用 `Annotated[..., Depends(...)]`；`response_model` 使用泛型 `Page[T]`；
  `request.url_for()` 返回 `str`，`request.session` 为 `MutableMapping[str, Any]`，读取 `oauth2_state` 时按 `str | None` 处理。
- **R-T06 存根策略**：默认 `ignore_missing_imports = False`；第三方库缺少 `py.typed` 时优先添加 `types-*` 存根包到
  `requirements-fastapi-dev.txt`；仅当无存根可用时，才允许按模块添加 `ignore_missing_imports = True` 覆盖，并在 PR 描述中逐条说明。
- **R-T07 `# type: ignore` 纪律**：禁止裸 `# type: ignore`，必须带错误码（`# type: ignore[attr-defined]`）并紧跟注释说明原因与对应偏差编号；
  门禁脚本 `grep -rn "type: ignore" fastapi_app tests_fastapi` 的结果必须为空或仅含带码带注释的行。

### 9.3 门禁命令（R-T08）

```powershell
.venv-fastapi\Scripts\python.exe -m mypy --strict --config-file mypy.ini fastapi_app tests_fastapi
# 期望：Success: no issues found in N source files
```

## 10. `pytest` 门禁标准与测试规范

### 10.1 配置与隔离（R-Q01 ～ R-Q03）

- **R-Q01 测试布局**：`tests_fastapi/` 下的文件与基线用例一一对应（附录 D）；新增 `test_contract.py` 承载契约断言。
- **R-Q02 配置隔离**：FastAPI 套件的 pytest 配置放在 `tests_fastapi/pytest.ini`，**不得**新增根目录 `pytest.ini`/修改 `pyproject.toml`/`tox.ini`
  （否则会改变基线 `pytest tests/` 的 rootdir 与收集行为）。`tests_fastapi/pytest.ini`：

```ini
[pytest]
addopts = -p no:logging --cov=fastapi_app --cov-branch --cov-report=term-missing --cov-report=xml:coverage.xml
```

  `coverage.xml` 复用基线已忽略的文件名（基线 `.gitignore` 仅忽略 `coverage.xml`/`.coverage*`，避免产生新的未忽略产物）。
- **R-Q03 显式路径调用**：`tests_fastapi/` 存在后，裸 `pytest`/`tox` 会同时收集两套测试并在各自环境中导入失败；
  所有门禁命令必须带显式路径（第 10.4 节），运行手册与 CI 同步更新。

### 10.2 夹具与移植规则（R-Q04 ～ R-Q07）

- **R-Q04 夹具**（`conftest.py`）：`settings`（`TestSettings`：`TESTING=True, DISABLE_AUTH=True, DATABASE_URL="sqlite://"`）、
  `settings_auth`（另加 `REFRESH_TOKEN_IN_BODY=True` 与假 provider `foo`，参数同基线 `TestConfigWithAuth`）、
  `app`（`create_app(settings)`，每个测试独立）、`session`（应用引擎的会话，用于造数与断言）、
  `client`（`TestClient(app, base_url="http://localhost:5000")`）。每个测试函数 `create_all()` → 预置用户 → 测试 → `drop_all()`。
- **R-Q05 逐字移植**：测试类名/方法名/断言保持不变；仅替换客户端 API：`rv.status_code` → `r.status_code`，`rv.json` → `r.json()`，
  `rv.headers` → `r.headers`；`client.post(url, auth=(...))` 写法在 httpx 中相同；`delete_cookie` 不再需要（基线即以 `Cookie:` 头手动回传）。
- **R-Q06 打桩目标迁移表**：

| 基线打桩 | 新打桩 |
|---|---|
| `mock.patch('api.tokens.send_email')` | `mock.patch('fastapi_app.routers.tokens.send_email')` |
| `mock.patch('api.models.naive_utcnow')` | 打桩**调用点所在模块**的 `naive_utcnow`（R-A09），通常为 `fastapi_app.services.tokens.naive_utcnow`；若签发路径还经过 `models`，一并打桩 |
| `mock.patch('api.tokens.requests.post')` / `.get` | `mock.patch('fastapi_app.oauth2.exchange_code')` / `fetch_user`，返回 `ProviderResponse(status_code, json)`；断言 `call_args` 的 url/data/headers 与基线测试期望一致 |

- **R-Q07 契约测试**（`test_contract.py`）：逐条断言附录 A 样本（错误体、校验错误结构、时间格式、相对 `url`、`Set-Cookie` 前缀与属性、
  `WWW-Authenticate` 两个取值、302 `Location`、`Allow` 不作断言）；元数据一致性（R-M13）；`"detail"` 键不存在（R-E07）。

### 10.3 门禁命令（R-Q08 ～ R-Q10）

```powershell
# FastAPI 套件（新栈）
.venv-fastapi\Scripts\python.exe -m pytest tests_fastapi/
.venv-fastapi\Scripts\python.exe -m flake8 fastapi_app tests_fastapi
.venv-fastapi\Scripts\python.exe -m mypy --strict --config-file mypy.ini fastapi_app tests_fastapi
# 基线回归（旧栈，只读运行）
.venv\Scripts\python.exe -m pytest tests/ -p no:logging --cov=api --cov-branch --cov-report=term-missing
```

- **R-Q08 通过标准**：FastAPI 套件 100% 通过；分支覆盖率 ≥ 95%（目标与基线一致为 100%，允许的 `# pragma: no cover` 仅限与基线
  等价的不可达/开发专用分支，并逐条注释）；flake8 零告警；mypy 零错误；基线 44 用例持续全部通过。
- **R-Q09 时间相关测试**：`TESTING=True` 使 `expire()` 延迟为 0；禁止真实 `sleep`；时间跳跃一律通过打桩 `naive_utcnow`。
- **R-Q10 测试独立**：禁止跨测试共享数据库状态；禁止依赖执行顺序；每个测试自建数据（与基线 `setUp` 语义一致）。

## 11. 其他工程关注点

- **R-O01 邮件**：`email.send_email(to: str, subject: str, template: str, **kwargs: object) -> None` 签名与基线一致；
  实现改为 `BackgroundTasks` + Jinja2 渲染 `fastapi_app/templates/{template}.txt|.html` + `smtplib`（`MAIL_*` 配置）。
  路由以 `mock.patch('fastapi_app.routers.tokens.send_email')` 为测试替身；开发环境默认 `MAIL_SERVER=localhost:25`，无服务时不影响接口返回（后台任务失败只记录日志）。
- **R-O02 CORS**：`USE_CORS=True` 时注册 `CORSMiddleware(allow_origins=["*"], allow_credentials=settings.CORS_SUPPORTS_CREDENTIALS,
  allow_methods=["*"], allow_headers=["*"])`，语义等价于 Flask-CORS 默认 + `supports_credentials`；基线无 CORS 测试，非契约。
- **R-O03 文档与首页**：`GET /` → 302 `/docs`；`/docs` Swagger UI；`DOCS_UI=elements` 时可切 elements UI（可选）；
  OpenAPI `title/version/tags` 按 R-A05。`/openapi.json` 即基线 `/apidoc` 的等价物。
- **R-O04 CLI（收尾批）**：`fastapi_app/cli.py` 用 click 实现 `fake users <N>`、`fake posts <N>`（逻辑照搬 `api/fake.py`：Faker 生成，
  每个用户随机 0～5 个关注者；帖子随机归属用户、`date_time_this_year()` 时间戳）与 `db upgrade`（调用 `alembic.config.main(argv=["upgrade","head"])`，
  读取 `alembic-fastapi.ini`）。调用方式：`.venv-fastapi\Scripts\python -m fastapi_app.cli fake users 10`。
- **R-O05 运行时**：`.venv-fastapi\Scripts\uvicorn fastapi_app.main:app --host 0.0.0.0 --port 5000`（开发加 `--reload`）；
  默认数据库 `sqlite:///<仓库根>/db.sqlite`（已被基线 `.gitignore` 的 `*.sqlite` 忽略）；gunicorn/Docker 不适用于新栈。
- **R-O06 安全**：`SECRET_KEY` 默认值 `top-secret!` 为基线行为，生产必须通过环境变量覆盖（文档提示，不改默认）；
  令牌仍为"服务端存储 + JWT 包装"（可撤销）；`DISABLE_AUTH` 仅限开发；日志不得输出密码、令牌、`SECRET_KEY`；
  `DEBUG=False` 时 500 描述不得回传 SQL 原文（R-E08）。
- **R-O07 代码风格**：flake8 默认规则（行宽 79），导入分组与基线一致（标准库 → 第三方 → 本包，组内按字母序，一行一导入）；
  代码注释与 docstring 使用英文（与基线代码库一致），工程文档使用中文。
- **R-O08 允许的无契约优化**：列表查询可用 `selectinload(Post.author)` 预加载作者以消除 N+1；分页 count 子查询保持单次；
  任何优化须有前后行为等价的测试证明。

## 12. 偏差记录（随实施追加，评审签字后生效）

| 编号 | 位置 | 偏差内容 | 类型 | 理由 | 影响 / 处理 |
|---|---|---|---|---|---|
| D-01 | `models.py` / `schemas/user.py`、`post.py` | 基线 `User.url`/`Post.url` 模型属性（依赖 `SERVER_NAME` 的绝对 URL）不迁移；`url`/`posts_url` 由表现层生成为相对路径 | 内部 | 响应契约实测即相对路径；绝对 URL 仅服务于模型级测试 | 基线 `test_user_model.test_url`、`test_post_model.test_url` 改为契约测试 `test_user_url_relative`/`test_post_url_relative` |
| D-02 | `services/users.py` | 不复制基线在"外层应用上下文已 push"时 `g` 跨请求泄漏、可能跳过唯一性校验的行为 | 行为修正 | 正确性/安全 | 唯一性校验在所有请求中一致生效 |
| D-03 | `errors.py` | 未处理异常返回 JSON 500（基线为 Flask HTML 500） | 非契约 | 响应一致性 | 无测试覆盖 |
| D-04 | `pagination.py` | 分页端点忽略未知查询参数（基线 webargs 对 `count`/`total` 等报 `Unknown field.`） | 非契约 | FastAPI 默认 | 无测试覆盖 |
| D-05 | `models.py` | `Updateable.update()` 改名 `update_from()` | 内部重命名 | 避免与 SQLAlchemy 语义混淆 | 无 |
| D-06 | `tests_fastapi/conftest.py` | 基线 `SERVER_NAME='localhost:5000'` 由 `TestClient(base_url=...)` 取代 | 测试基座 | 框架差异 | 无 |
| D-07 | `oauth2.py` / `config.py` | `OAUTH2_PROVIDERS` 不再定义在配置类中，改为代码注册表，`client_id/secret` 仍读自同名环境变量 | 结构 | pydantic-settings 不能解析 callable | 环境变量名与语义不变 |
| D-08 | 入口 | 新增 ASGI 入口 `fastapi_app.main:app`；`microblog.py` 保持只读并存 | 结构 | 增量并存策略 | 部署文件变更需单独审批 |

偏差登记规则：新增偏差必须写明编号、类型（行为修正 / 非契约 / 内部 / 结构 / 测试基座）、理由与影响；
"行为修正"类必须经评审明确批准；任何未被登记的行为差异视为缺陷。

## 13. 评审清单

实施每个批次时，评审者按以下清单逐项核对（全部勾选方可合并）：

**边界与结构**：□ 未修改 R-B04 只读清单中的任何文件（`git diff --stat baseline-flask -- api tests requirements*.txt pyproject.toml tox.ini alembic.ini migrations config.py microblog.py` 为空）
□ 新代码仅位于 `fastapi_app/`、`tests_fastapi/` 及 R-B05 允许的根配置 □ 无 `import api/tests/config/microblog`（R-B06）□ 依赖只写入 `requirements-fastapi*.txt` 且共用版本对齐（R-B09/R-B10）
□ `fastapi_app/__init__.py` 无导入副作用（R-A02）□ 路由 `name`/前缀与基线一致（R-A03/R-A04）

**数据层**：□ 表结构/索引/外键逐列对齐 4.1 表（R-M02）□ 仅用 `Mapped[]`/`mapped_column`/`WriteOnlyMapped`，无 legacy API（R-M03/R-M05/R-T03）
□ 所有 DB 访问显式 `session`，模型无会话逻辑（R-A06/R-A07）□ 内存 SQLite 使用 `StaticPool`（R-M07）□ 提交语义与基线一致（R-M09）□ `after` 规范化为 naive UTC（R-M10）

**Schema 与校验**：□ In/UpdateIn/Out 拆分且 Out 不含密码（R-S01/R-S09）□ `extra="forbid"` / `from_attributes`（R-S02）□ 约束与消息逐字对齐（R-S03）
□ 多字段错误全部返回（R-S04）□ `url`/`posts_url` 相对路径（R-S06）□ 时间 `isoformat()+'Z'`（R-S08）□ 唯一性校验在服务层（R-S11）□ `PUT /me` 密码规则（R-S12）

**鉴权与配置**：□ Basic/Bearer 401 头部逐字一致（R-U01/R-U02）□ `DISABLE_AUTH` 旁路不提交（R-U02/R-M09）□ 刷新重用触发 `revoke_all`（R-U05）
□ Cookie 名称/Path/Secure/HttpOnly/SameSite 逻辑（R-U08）□ OAuth2 302 `Location` 编码与回调外呼可替身（R-U10/R-U11）□ `Settings` 默认值与附录 B 一致（R-U13）

**错误契约**：□ `ApiError` + 处理器覆盖框架 `HTTPException`（R-E02）□ 错误体三键 + `errors` 嵌套结构与消息（R-E05/R-E06）□ 无 `detail` 泄漏（R-E07）
□ `IntegrityError`/`SQLAlchemyError` 处理与 `rollback`（R-E08）□ 204 无体、302 而非 307（R-E10）

**分页**：□ 7 个端点的排序与 `after` 类型（R-P01）□ 全部边界规则（R-P02）□ 游标取数/计数条件（R-P03）□ 无 FastAPI 直接 422（R-P04）□ `{id:int}` 路由顺序（R-P08）

**门禁**：□ `mypy --strict` 零错误且无 `sqlalchemy.ext.mypy.plugin`（R-T01/R-D03）□ 无裸 `type: ignore`（R-T07）□ `pytest tests_fastapi/` 全通过且覆盖率达标（R-Q08）
□ 基线 `pytest tests/` 44 通过（R-B02/R-Q08）□ flake8 零告警（R-Q08）□ 新增偏差已登记（第 12 章）

## 附录 A　基线契约快照（2026-12-03 于 `.venv` 内存库实测，`test_contract.py` 以此为断言对象）

> 说明：键顺序按基线输出（字母序），不作契约；`...` 省略处为同一段固定描述文本。

| # | 触发 | 状态 / 头部 | 响应体 |
|---|---|---|---|
| A1 | `POST /api/users` `{"username":"1user","email":"u@example.com","password":"foo"}` | 400 | `{"code":400,"description":"The server found one or more errors in the information that you sent.","errors":{"json":{"username":["Username must start with a letter"]}},"message":"Validation Error"}` |
| A2 | `POST /api/users` `{"username":"x","email":"bad","password":"fo"}` | 400 | `{...,"errors":{"json":{"email":["Not a valid email address."],"password":["Shorter than minimum length 3."],"username":["Length must be between 3 and 64."]},"message":"Validation Error"}` |
| A3 | `GET /api/posts?limit=abc` | 400 | `{...,"errors":{"query":{"limit":["Not a valid integer."]}},"message":"Validation Error"}` |
| A4 | `POST /api/users` body=`notjson`（`text/plain`） | 400 | `{...,"errors":{"json":{"email":["Missing data for required field."],"password":["Missing data for required field."],"username":["Missing data for required field."]}},"message":"Validation Error"}` |
| A5 | `GET /api/posts?offset=-2` 或 `?limit=0` 或 `PUT /api/me {"password":"bar"}` | 400 | `{"code":400,"description":"The browser (or proxy) sent a request that this server could not understand.","message":"Bad Request"}` |
| A6 | `GET /api/posts?offset=1&after=2021-01-01T00:00:00` | 400 | `{...,"errors":{"query":{"_schema":["Cannot specify both offset and after"]}},"message":"Validation Error"}` |
| A7 | `POST /api/users` `{"username":"other","email":"test@example.com","password":"foo"}` | 400 | `{...,"errors":{"json":{"email":["Use a different email."]}},"message":"Validation Error"}`（用户名冲突同理：`"username":["Use a different username."]`） |
| A8 | 唯一约束兜底 | 400 | `{"code":400,"description":"UNIQUE constraint failed: users.username","message":"Database integrity error"}` |
| A9 | `GET /api/users/99`、`GET /api/users/nobody`、未知 OAuth2 provider | 404 | `{"code":404,"description":"The requested URL was not found on the server. If you entered the URL manually please check your spelling and try again.","message":"Not Found"}` |
| A10 | `DELETE /api/users` | 405（无 `Allow` 头） | `{"code":405,"description":"The method is not allowed for the requested URL.","message":"Method Not Allowed"}` |
| A11 | 重复关注 / 取关未关注 | 409 | `{"code":409,"description":"A conflict happened while processing the request. The resource might have been modified while the request was being processed.","message":"Conflict"}` |
| A12 | 无 / 错误 Bearer | 401，`WWW-Authenticate: Bearer realm="Authentication Required"` | `{"code":401,"description":"The server could not verify that you are authorized to access the URL requested. You either supplied the wrong credentials (e.g., a bad password), or your browser doesn't understand how to supply the credentials required.","message":"Unauthorized"}` |
| A13 | Basic 无凭据 / 错误凭据 | 401，`WWW-Authenticate: Form` | 同 A12 体 |
| A14 | `GET /api/users/1` | 200 | `{"about_me":null,"avatar_url":"https://www.gravatar.com/avatar/55502f40dc8b7c769880b10874abc9d0?d=identicon","email":"test@example.com","first_seen":"2026-12-03T08:41:24.978228Z","has_password":true,"id":1,"last_seen":"2026-12-03T08:41:24.996230Z","posts_url":"/api/users/1/posts","url":"/api/users/1","username":"test"}` |
| A15 | `GET /api/posts/{id}`（微秒 123456） | 200 | `{"author":{...A14 的用户对象...},"id":1,"text":"hello","timestamp":"2026-12-03T08:41:24.123456Z","url":"/api/posts/1"}` |
| A16 | `GET /api/posts?limit=2` | 200 | `{"data":[...A15...],"pagination":{"count":1,"limit":2,"offset":0,"total":1}}` |
| A17 | `POST /api/tokens`（Basic，`REFRESH_TOKEN_IN_BODY=True`） | 200，`Set-Cookie: refresh_token=<43字符>; Secure; HttpOnly; Path=/api/tokens; SameSite=None` | `{"access_token":"<JWT>","refresh_token":"<43字符>"}` |
| A18 | `GET /` | 302，`Location: /docs` | HTML 跳转页（非契约） |

## 附录 B　配置项映射表（`config.py` → `fastapi_app/config.py::Settings`）

| `config.py` 属性 | 环境变量 | 基线默认值 | `Settings` 字段（同名大写） | 备注 |
|---|---|---|---|---|
| `ALCHEMICAL_DATABASE_URL` | `DATABASE_URL` | `sqlite:///<仓库根>/db.sqlite` | `DATABASE_URL: str` | 字段改名，环境变量不变 |
| `ALCHEMICAL_ENGINE_OPTIONS['echo']` | `SQL_ECHO` | `False` | `SQL_ECHO: bool` | |
| `SECRET_KEY` | `SECRET_KEY` | `'top-secret!'` | `SECRET_KEY: str` | |
| `DISABLE_AUTH` | `DISABLE_AUTH` | `False` | `DISABLE_AUTH: bool` | |
| `ACCESS_TOKEN_MINUTES` | 同名 | `15` | `ACCESS_TOKEN_MINUTES: int` | |
| `REFRESH_TOKEN_DAYS` | 同名 | `7` | `REFRESH_TOKEN_DAYS: int` | |
| `REFRESH_TOKEN_IN_COOKIE` | 同名 | `True`（`'yes'`） | `REFRESH_TOKEN_IN_COOKIE: bool` | |
| `REFRESH_TOKEN_IN_BODY` | 同名 | `False` | `REFRESH_TOKEN_IN_BODY: bool` | |
| `RESET_TOKEN_MINUTES` | 同名 | `15` | `RESET_TOKEN_MINUTES: int` | |
| `PASSWORD_RESET_URL` | 同名 | `'http://localhost:3000/reset'` | `PASSWORD_RESET_URL: str` | |
| `USE_CORS` | 同名 | `True` | `USE_CORS: bool` | |
| `CORS_SUPPORTS_CREDENTIALS` | 无 | `True` | `CORS_SUPPORTS_CREDENTIALS: bool` | 无环境变量 |
| `OAUTH2_PROVIDERS[...]['client_id'/'client_secret']` | `GITHUB_CLIENT_ID`、`GITHUB_CLIENT_SECRET`、`GOOGLE_CLIENT_ID`、`GOOGLE_CLIENT_SECRET` | `None` | 同名 `str \| None` | provider 静态部分见 R-U09 注册表（D-07） |
| `OAUTH2_REDIRECT_URI` | 同名 | `'http://localhost:3000/oauth2/{provider}/callback'` | `OAUTH2_REDIRECT_URI: str` | 含 `{provider}` 占位 |
| `APIFAIRY_TITLE` / `APIFAIRY_VERSION` / `APIFAIRY_UI` / `APIFAIRY_TAGS` | `DOCS_UI` | `'Microblog API'` / `'1.0'` / `'elements'` / `['tokens','users','posts']` | `APIFAIRY_TITLE`、`APIFAIRY_VERSION`、`APIFAIRY_UI: str`；tags 为代码常量 | 保留原环境变量名以兼容部署 |
| `MAIL_SERVER` / `MAIL_PORT` / `MAIL_USE_TLS` / `MAIL_USERNAME` / `MAIL_PASSWORD` / `MAIL_DEFAULT_SENDER` | 同名 | `'localhost'` / `25` / `False` / `None` / `None` / `'donotreply@microblog.example.com'` | 同名 | 与 `.env.example` 一致 |
| Flask `DEBUG`（`.flaskenv` 的 `FLASK_DEBUG`） | `DEBUG` | `False` | `DEBUG: bool` | uvicorn `--reload` 单独控制 |
| Flask `TESTING` / `SERVER_NAME` | — | — | `TESTING: bool = False`；`SERVER_NAME` 不迁移 | 测试用 `TestSettings`、`TestClient(base_url)`（D-06） |

## 附录 C　Werkzeug HTTP 异常 `name` / `description` 对照表（`errors.py` 的查表来源）

| 状态 | `name`（→ `message`） | `description` |
|---|---|---|
| 400 | Bad Request | The browser (or proxy) sent a request that this server could not understand. |
| 401 | Unauthorized | The server could not verify that you are authorized to access the URL requested. You either supplied the wrong credentials (e.g., a bad password), or your browser doesn't understand how to supply the credentials required. |
| 403 | Forbidden | You don't have the permission to access the requested resource. It is either read-protected or not readable by the server. |
| 404 | Not Found | The requested URL was not found on the server. If you entered the URL manually please check your spelling and try again. |
| 405 | Method Not Allowed | The method is not allowed for the requested URL. |
| 409 | Conflict | A conflict happened while processing the request. The resource might have been modified while the request was being processed. |
| 500 | Internal Server Error | The server encountered an internal error and was unable to complete your request. Either the server is overloaded or there is an error in the application. |

表中 400/401/404/405/409 已在附录 A 实测核对；403/500 文本取自 Werkzeug 3.0.3，试点阶段由契约测试与基线 403 实测补齐核对。

## 附录 D　基线 44 用例 → `tests_fastapi/` 映射表

| 基线文件（用例数） | 用例 | 目标位置 |
|---|---|---|
| `tests/test_auth.py`（13） | test_no_auth, test_get_token, test_get_token_in_cookie_only, test_get_token_in_body_only, test_token_expired, test_refresh_token, test_refresh_token_failure, test_refresh_revoke_all, test_revoke, test_no_login, test_bad_login, test_reset_password, test_oauth | `tests_fastapi/test_tokens.py::TestTokens`（同名同断言，夹具改用 `settings_auth`） |
| `tests/test_token_model.py`（1） | test_token_clean | `tests_fastapi/test_tokens.py::TestTokenService` |
| `tests/test_users.py`（9） | test_create_user, test_create_invalid_user, test_get_users, test_get_user, test_get_me, test_edit_user_no_changes, test_edit_me, test_edit_password, test_follow_unfollow | `tests_fastapi/test_users.py::TestUsers` |
| `tests/test_user_model.py`（6） | test_password_hashing, test_avatar, test_follow, test_get_users, test_follow_posts | `tests_fastapi/test_users.py::TestUserService` |
| 同上 | test_url | 由契约测试 `test_contract.py::test_user_url_relative` 取代（D-01） |
| `tests/test_posts.py`（5） | test_new_post, test_edit_post, test_delete_post, test_post_feed, test_permissions | `tests_fastapi/test_posts.py::TestPosts` |
| `tests/test_post_model.py`（1） | test_url | 由契约测试 `test_contract.py::test_post_url_relative` 取代（D-01） |
| `tests/test_pagination.py`（9） | test_pagination_default, test_pagination_page, test_pagination_last, test_pagination_invalid, test_pagination_custom_limit, test_pagination_large_per_page, test_pagination_offset_and_after, test_pagination_after_desc, test_pagination_after_asc | `tests_fastapi/test_pagination.py::TestPagination` |
| 新增 | 附录 A 全部样本、元数据一致性、无 `detail` 键、`{id:int}` 路由语义（`/api/users/abc`→404） | `tests_fastapi/test_contract.py` |

合计：移植 44 个基线用例中的 42 个同名用例 + 2 个由契约测试取代 + 新增契约测试；基线套件保持原样继续运行。

---
*MIGRATION_RULES.md v1 草案结束。修订须同步更新文档信息表中的版本号，并在第 12 章追加偏差记录。*
