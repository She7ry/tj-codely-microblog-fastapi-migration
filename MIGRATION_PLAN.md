# Microblog API 分步迁移计划（MIGRATION_PLAN）v1

| 项目 | 内容 |
|---|---|
| 文档版本 | v1（草案，待评审） |
| 日期 | 2026-12-03 |
| 基线 | `microblog-api` @ `e250d7115b47010ff0e7051d5868485fff4e32fb`，Tag `baseline-flask` |
| 开发分支 | `feat/migrate-to-fastapi` |
| 规则来源 | `MIGRATION_RULES.md` v1（规则编号 `R-*` 在本文中直接引用，不重复定义） |
| 阶段 0 产出（前置条件） | Python 3.12.10（`%LOCALAPPDATA%\Programs\Python\Python312`）；基线 `.venv`：44 passed / 13.16 s / 覆盖率 100% / flake8 零告警；契约快照（规则书附录 A） |

## 目录

1. 总体策略与批次总览
2. 批次 0：公共底座 + `tokens` 试点
3. 批次 A：`users`
4. 批次 B：`posts` 与 `feed`
5. 收尾批：CLI、入口切换与全量回归
6. 门禁汇总与 CI 建议
7. 风险登记册
8. 进度跟踪表
9. 命令速查（Windows PowerShell）

## 1. 总体策略与批次总览

### 1.1 策略

- **小步试点、逐批扩大**：先搭公共底座并用端点数适中、鉴权/ Cookie/ OAuth2 最复杂的 `tokens` 模块试点，验证规则书可落地性；
  再迁业务资源（`users` → `posts`/`feed`）；最后做 CLI、入口切换与全量回归。
- **契约锁定先行**：试点批第一件事是把规则书附录 A 的样本写成契约测试（在 Flask 基线上先跑通一次以确认样本无误，再在 FastAPI 上跑）。
- **两套并存、互不引用**：Flask 基线只读运行作对照；FastAPI 新包独立构建、独立测试；每批结束仓库可构建、可测试、可回退。
- **每批一个合并请求（可拆多个小提交）**：提交信息使用 `feat(fastapi): ...` / `test(fastapi): ...` / `chore(fastapi): ...` 前缀；
  合并前须通过第 6 章门禁并完成规则书第 13 章评审清单。

### 1.2 批次总览

| 批次 | 范围 | 主要新增文件 | 新增/移植用例 | 门禁要点 |
|---|---|---|---|---|
| 0 试点 | 环境、配置、DB 底座、模型、错误契约、鉴权、邮件、OAuth2、`tokens` 路由与测试 | `requirements-fastapi*.in/.txt`、`mypy.ini`、`fastapi_app/{__init__,main,config,dates,db,models,auth,errors,pagination,email,oauth2}.py`、`schemas/{common,token,user,post}.py`、`services/tokens.py`、`routers/tokens.py`、`templates/reset.*`、`tests_fastapi/{pytest.ini,conftest,test_contract,test_tokens}.py` | 移植 14（13 + 1）+ 契约测试 | mypy / pytest / flake8 / 基线 44 |
| A | `users` 资源、关注关系、字符串游标分页 | `services/users.py`、`routers/users.py`、`tests_fastapi/test_users.py` | 移植 14（9 + 5）+ 2 个 url 契约 | 同上 |
| B | `posts`、用户帖子、`feed`、日期时间游标分页 | `services/posts.py`、`routers/posts.py`、`tests_fastapi/test_posts.py`、`tests_fastapi/test_pagination.py` | 移植 15（5 + 1 + 9） | 同上 |
| 收尾 | CLI（fake/db upgrade）、Alembic 新环境、入口切换、全量回归、文档 | `fastapi_app/cli.py`、`alembic-fastapi.ini`、`migrations_fastapi/{env.py,script.py.mako}`、`README-FASTAPI.md`、（经批准）CI 工作流 | CLI 冒烟 + 全量 | 全量回归矩阵（第 5.5 节） |

移植合计：基线 44 用例中 42 个同名移植 + 2 个由契约测试取代（规则书附录 D）。

## 2. 批次 0：公共底座 + `tokens` 试点

### 2.1 目标与范围

1. 建立独立环境与门禁脚本，使后续批次"开箱即跑"。
2. 落地规则书第 2～10 章的全部底座：配置、引擎/会话、三个模型与关联表、错误契约、鉴权依赖、分页模块、邮件、OAuth2、应用工厂。
3. 迁移 `api/tokens.py` 的 7 个端点，并以基线 `test_auth.py`（13）与 `test_token_model.py`（1）验证。
4. 固化契约测试（规则书附录 A 全部样本），后续批次复用。

**不在范围**：`users`/`posts` 路由（但 `User`/`Post` 模型与 `UserOut`/`PostOut` schema 在本批定义，供契约测试与后续批次使用）、CLI、Alembic 环境、入口切换。

### 2.2 文件清单

| 路径 | 职责 | 关键规则 |
|---|---|---|
| `requirements-fastapi.in` / `.txt` | 运行时依赖（锁定） | R-B09 ～ R-B11，第 3.1 节清单 |
| `requirements-fastapi-dev.in` / `.txt` | 开发依赖（pytest/pytest-cov/flake8/mypy/httpx/存根） | R-D04、R-T06 |
| `mypy.ini` | 严格类型门禁配置 | R-T01 |
| `.venv-fastapi/`（本地，不入库） | 独立虚拟环境 | R-B11；写入 `.git/info/exclude`（R-B08） |
| `fastapi_app/__init__.py` | `__version__ = "1.0"` | R-A02 |
| `fastapi_app/config.py` | `Settings`、`get_settings()` | R-U13 ～ R-U15，附录 B |
| `fastapi_app/dates.py` | `aware_utcnow()`、`naive_utcnow()` | 字节复制 `api/dates.py` |
| `fastapi_app/db.py` | `Base`、`make_engine()`、`sessionmaker`、`get_db()` | R-M01、R-M07、R-M08 |
| `fastapi_app/models.py` | `followers`、`Token`、`User`、`Post`、`Updateable` | R-M02 ～ R-M06、R-M11 |
| `fastapi_app/errors.py` | `ApiError`、`AuthError`、`ValidationError` 映射、处理器 | R-E01 ～ R-E10 |
| `fastapi_app/auth.py` | `get_basic_user`、`get_current_user` | R-U01 ～ R-U03 |
| `fastapi_app/pagination.py` | `PaginationParams`、`paginate()`、`Page[T]` | R-P02 ～ R-P06（本批仅单元覆盖，端点在 A/B 批） |
| `fastapi_app/email.py` | `send_email()` | R-O01 |
| `fastapi_app/oauth2.py` | `OAuth2Provider`、注册表、`exchange_code()`、`fetch_user()`、state 存取 | R-U09 ～ R-U12 |
| `fastapi_app/schemas/common.py` | `Empty`、`Pagination`、`Page[T]`、时间序列化器、`url` 注入 validator | R-S06、R-S08 |
| `fastapi_app/schemas/user.py` | `UserIn`、`UserUpdateIn`、`UserOut` | R-S01 ～ R-S03 |
| `fastapi_app/schemas/post.py` | `PostIn`、`PostUpdateIn`、`PostOut` | R-S01 ～ R-S03、R-S07 |
| `fastapi_app/schemas/token.py` | `TokenIn`、`TokenOut`、`PasswordResetRequestIn`、`PasswordResetIn`、`OAuth2In` | R-S01、R-S03 |
| `fastapi_app/services/tokens.py` | 签发/刷新/撤销/清理/重置令牌（显式 `session`） | R-U04 ～ R-U07、R-M09 |
| `fastapi_app/routers/tokens.py` | `/api/tokens`（POST/PUT/DELETE）、`/api/tokens/reset`（POST/PUT）、`/api/tokens/oauth2/{provider}`（GET/POST） | R-A03、R-U08、R-U10、R-U11 |
| `fastapi_app/templates/reset.{txt,html}` | 邮件模板（字节复制） | R-B07 |
| `fastapi_app/main.py` | `create_app()`、`app`、lifespan、中间件（CORS、Session）、异常处理器、路由注册、`GET /` | R-A01、R-A04、R-A05、R-O02、R-U12 |
| `tests_fastapi/pytest.ini` | 套件配置 | R-Q02 |
| `tests_fastapi/conftest.py` | `TestSettings`、`TestSettingsWithAuth`、fixtures | R-A12、R-Q04 |
| `tests_fastapi/test_contract.py` | 附录 A 契约、元数据一致性、无 `detail` | R-Q07 |
| `tests_fastapi/test_tokens.py` | `TestTokens`（13）、`TestTokenService`（1） | 附录 D |

### 2.3 实施步骤（按序）

1. **环境**：`py -3.12 -m venv .venv-fastapi`；编写 `.in` 并 `pip-compile` 生成两份 `.txt`；`pip install -r requirements-fastapi.txt -r requirements-fastapi-dev.txt`；
   将 `.venv-fastapi/` 与 `.codely-cli/` 写入 `.git/info/exclude`（本地操作，不产生受控变更）。
2. **门禁脚本可运行性**：先放空的 `fastapi_app/__init__.py` 与 `tests_fastapi/__init__.py`，确认
   `mypy --strict --config-file mypy.ini fastapi_app tests_fastapi`、`pytest tests_fastapi/`、`flake8 ...` 三条命令可执行并返回 0。
3. **配置与数据层**：`config.py` → `dates.py` → `db.py` → `models.py`；写 `test_contract.py::test_metadata_parity`（R-M13）。
4. **错误契约**：`errors.py` + 在 `main.py` 注册处理器；用 `TestClient` 对一个临时探针路由验证 A1～A13 的体与头部（探针在合并前删除，仅用于自测）。
5. **鉴权与令牌服务**：`auth.py`、`services/tokens.py`；移植 `test_token_model.py` → `TestTokenService::test_token_clean`。
6. **Schema 与路由**：`schemas/*`、`routers/tokens.py`、`email.py`、`oauth2.py`、`main.py` 完整装配。
7. **移植测试**：`test_auth.py` → `TestTokens`（13 个，按 R-Q05/R-Q06 调整客户端 API 与打桩目标）。
8. **契约测试**：补齐附录 A 中与 tokens 相关的样本（A3/A4/A5/A6/A8～A13/A17/A18）；A1/A2/A7/A14～A16 涉及 users/posts，本批可先写成 `xfail(strict=True)` 占位，A/B 批转绿。
9. **门禁与评审**：运行第 2.6 节命令；按规则书第 13 章自检；提交。

### 2.4 关键实现要点（tokens 专属）

- `token_response()` 必须返回 `JSONResponse` 以便 `set_cookie`，`refresh_token` 在 `REFRESH_TOKEN_IN_BODY=False` 时输出 `null`（A17 的变体）。
- `DELETE /api/tokens`、`POST|PUT /api/tokens/reset` 返回 `Response(status_code=204)`，`response_model=None`（R-E10）。
- `GET /api/tokens/oauth2/{provider}` 用 `RedirectResponse(status_code=302)`；`Location` 以 `urllib.parse.urlencode` 生成（R-U10）。
- `SessionMiddleware` 的 `secret_key` 来自 `Settings.SECRET_KEY`；`oauth2_state` 读取按 `str | None` 处理（R-T05）。
- `DISABLE_AUTH` 旁路：`session.get(User, 1)` 后 `ping()` 不提交（R-U02）；用户 1 不存在时抛 `RuntimeError` → JSON 500（基线为 AttributeError → HTML 500，归入 D-03）。
- `send_email` 在 `routers/tokens.py` 中以 `from fastapi_app.email import send_email` 导入，测试打桩该名字（R-Q06）。
- `TestClient(app, base_url="http://localhost:5000")`；`TestSettingsWithAuth` 必须复刻 `REFRESH_TOKEN_IN_BODY=True` 与假 provider `foo` 的全部字段（含 `redirect_uri` 模板与 `get_user_email` lambda）。
- 时间跳跃测试（`test_token_expired`）打桩 `fastapi_app.services.tokens.naive_utcnow`（R-A09/R-Q06）。

### 2.5 测试清单

| 组 | 用例 | 来源 |
|---|---|---|
| `TestTokenService` | test_token_clean | `tests/test_token_model.py` |
| `TestTokens` | test_no_auth, test_get_token, test_get_token_in_cookie_only, test_get_token_in_body_only, test_token_expired, test_refresh_token, test_refresh_token_failure, test_refresh_revoke_all, test_revoke, test_no_login, test_bad_login, test_reset_password, test_oauth | `tests/test_auth.py` |
| `TestContract`（本批转绿） | test_metadata_parity, test_validation_query_non_int (A3), test_body_not_json (A4), test_bad_request_bodies (A5 的 limit/offset), test_offset_and_after (A6), test_not_found (A9), test_method_not_allowed (A10), test_bearer_401_header (A12), test_basic_401_header (A13), test_token_cookie (A17), test_root_redirect (A18), test_no_detail_key | 规则书附录 A |

### 2.6 门禁命令与完成定义（DoD）

```powershell
.venv-fastapi\Scripts\python.exe -m mypy --strict --config-file mypy.ini fastapi_app tests_fastapi
.venv-fastapi\Scripts\python.exe -m pytest tests_fastapi/
.venv-fastapi\Scripts\python.exe -m flake8 fastapi_app tests_fastapi
.venv\Scripts\python.exe -m pytest tests/ -p no:logging --cov=api --cov-branch --cov-report=term-missing
git diff --stat baseline-flask -- api tests requirements.txt requirements-dev.txt pyproject.toml tox.ini alembic.ini migrations config.py microblog.py   # 期望无输出
```

DoD：① 四条命令全部达标（R-Q08）；② 14 个移植用例同名同断言通过；③ 本批契约测试转绿、占位用例显式 `xfail`；④ 偏差表新增条目均有评审意见；⑤ 评审清单"边界与结构 / 鉴权与配置 / 错误契约 / 门禁"四组全部勾选。

### 2.7 风险与回退

- 风险：校验消息映射层工作量超预期（marshmallow 文案 vs Pydantic 错误类型）；`email-validator` 与 marshmallow 的邮箱语义差异；
  httpx 对 302/Cookie 的处理差异。缓解：契约测试驱动，先跑通基线样本再写实现；邮箱语义差异仅在基线测试之外，登记偏差即可。
- 回退：本批仅新增文件，回退 = `git revert` 本批提交；基线不受影响。

## 3. 批次 A：`users`

### 3.1 目标与范围

迁移 `api/users.py` 的 13 个端点：`POST /users`、`GET /users`、`GET /users/{id}`、`GET /users/{username}`、`GET /me`、`PUT /me`、
`GET /me/following`、`GET /me/followers`、`GET|POST|DELETE /me/following/{id}`、`GET /users/{id}/following`、`GET /users/{id}/followers`；
落地唯一性校验服务、关注关系服务与字符串游标分页；转绿契约样本 A1、A2、A7、A14，并以两个相对 `url` 契约测试取代基线模型 `test_url`（D-01）。

### 3.2 文件清单

| 路径 | 职责 | 关键规则 |
|---|---|---|
| `fastapi_app/services/users.py` | `create_user`、`get_user`、`get_user_by_username`、`update_user`、`assert_unique`、`is_following`、`follow`、`unfollow`、`list_following`、`list_followers`（返回 `Select`） | R-A06、R-S11、R-M05 |
| `fastapi_app/routers/users.py` | 13 个端点，`name=` 与基线一致 | R-A03、R-P01、R-P08 |
| `tests_fastapi/test_users.py` | `TestUsers`（9）、`TestUserService`（5） | 附录 D |
| `tests_fastapi/test_contract.py`（追加） | A1、A2、A7、A14、`test_user_url_relative`、`test_int_path_converter_fallback` | R-Q07 |

### 3.3 实施步骤

1. `services/users.py`：先写查询与校验函数（显式 `session`），在 `TestUserService` 中用 `session` fixture 直接测试（移植 `test_user_model.py` 的 5 个用例）。
2. `routers/users.py`：先做 `GET /users/{user_id:int}` + `GET /users/{username}` 双路由并写契约测试 `test_int_path_converter_fallback`
   （`/api/users/abc`、`/api/users/1.5`、`/api/users/-1` → 404），再做其余端点。
3. `UserOut` 的 `url`/`posts_url` 注入（R-S06）：实现 `model_validator(mode="wrap")` 读取 `context["request"]`，嵌套场景留给 B 批的 `PostOut.author` 复用。
4. 移植 `test_users.py` 的 9 个用例（R-Q05/R-Q06）。
5. 字符串游标分页：`GET /me/following|followers`、`GET /users/{id}/following|followers` 使用 `order_by=User.username`、`after: str`；
   基线 `test_pagination_after_asc` 依赖 26 个关注者，归入 B 批的 `TestPagination` 统一覆盖，本批用 `test_follow_unfollow` 验证基本分页体。
6. 门禁与评审。

### 3.4 关键实现要点

- `assert_unique(session, username=..., email=..., current_user=...)`：分别检查；`current_user=None` 用于注册；冲突 → `ValidationError(errors={"json": {...}})`（R-S11）。
- `PUT /me`：`data = payload.model_dump(exclude_unset=True)`；若含 `password`：无 `old_password` → `ApiError(400)`；`old_password` 错误 → 校验错误
  `{"json": {"old_password": ["Password is incorrect"]}}`；随后 `user.update_from(data)` 并提交。注意基线 `validate_old_password` 在**字段级校验之后**执行，
  且仅当 `old_password` 出现时执行（R-S04/R-S12）。
- 关注关系：`follow()`/`unfollow()` 执行 `followers` 表的 `insert`/`delete`；`is_following()` 保留基线写法
  `select(User).where(User.id == user.id, User.following.contains(other))`；提交由路由完成（R-M09）。
- 端点状态码：`GET /me/following/{id}` → 204 或 404；`POST` → 204 / 404（目标不存在）/ 409（已关注）；`DELETE` → 204 / 404 / 409（未关注）。
- `UserOut` 字段集合与 A14 完全一致（`about_me`、`avatar_url`、`email`、`first_seen`、`has_password`、`id`、`last_seen`、`posts_url`、`url`、`username`）。

### 3.5 测试清单

| 组 | 用例 |
|---|---|
| `TestUsers` | test_create_user, test_create_invalid_user, test_get_users, test_get_user, test_get_me, test_edit_user_no_changes, test_edit_me, test_edit_password, test_follow_unfollow |
| `TestUserService` | test_password_hashing, test_avatar, test_follow, test_get_users, test_follow_posts |
| `TestContract`（追加） | A1 bad_username_first_char, A2 multiple_field_errors, A7 uniqueness_conflict, A14 user_json_shape（含相对 url、`Z` 时间）, test_user_url_relative, test_int_path_converter_fallback |

### 3.6 门禁与 DoD

门禁命令同第 2.6 节。DoD：① 门禁全部达标；② 14 个移植用例同名通过；③ A1/A2/A7/A14 转绿；④ 基线 `test_user_model.test_url` 的替代测试通过；
⑤ 评审清单新增勾选"Schema 与校验""分页（字符串游标部分）"两组。

### 3.7 风险与回退

- 风险：`UserOut` 的 context 注入在嵌套与分页响应中遗漏导致 `url` 为空；`{username}` 路由误捕获纯数字路径。缓解：契约测试覆盖分页中的每个元素；
  `test_int_path_converter_fallback` 固化路由语义。
- 回退：`git revert` 本批提交；批次 0 不受影响。

## 4. 批次 B：`posts` 与 `feed`

### 4.1 目标与范围

迁移 `api/posts.py` 的 7 个端点：`POST /posts`、`GET /posts`、`GET /posts/{id}`、`PUT /posts/{id}`、`DELETE /posts/{id}`、
`GET /users/{id}/posts`、`GET /feed`；完成日期时间游标分页；转绿契约样本 A15、A16；移植 `test_pagination.py` 全部 9 个用例。

### 4.2 文件清单

| 路径 | 职责 | 关键规则 |
|---|---|---|
| `fastapi_app/services/posts.py` | `create_post`、`get_post`、`update_post`、`delete_post`、`list_posts`、`list_user_posts`、`feed_query`（返回 `Select`） | R-A06、R-M05 |
| `fastapi_app/routers/posts.py` | 7 个端点（含挂在 `/api/users/{user_id:int}/posts` 的路由，与基线一致归属 posts 蓝图） | R-A03、R-P01、R-P08 |
| `tests_fastapi/test_posts.py` | `TestPosts`（5）、`TestPostService` | 附录 D |
| `tests_fastapi/test_pagination.py` | `TestPagination`（9） | 附录 D |
| `tests_fastapi/test_contract.py`（追加） | A15、A16、`test_post_url_relative`、`test_after_accepts_z_suffix` | R-Q07 |

### 4.3 实施步骤

1. `services/posts.py` + `TestPosts` 的 `test_new_post/test_edit_post/test_delete_post`（基础 CRUD）。
2. 所有权与权限：`test_permissions`（非作者 `PUT`/`DELETE` → 403）。
3. `feed_query()`：照搬基线 `followed_posts_select()`（`aliased(User)` + `join(Post.author.of_type(Author))` + `isouter` join `Author.followers` +
  `group_by(Post)` + `where(or_(Post.author == user, User.id == user.id))`），移植 `test_post_feed` 与 `TestUserService::test_follow_posts`（若 A 批已覆盖则跳过）。
4. 日期时间分页：`PaginationParams.after` 在 posts 类端点解析为 `datetime`（R-P02/R-P03），规范化 naive UTC（R-M10）；移植 `TestPagination` 9 个用例。
5. `PostOut` 嵌套 `author: UserOut`（context 透传，R-S06/R-S07）；契约测试 A15/A16。
6. 门禁与评审。

### 4.4 关键实现要点

- `text` 约束 1～280（R-S03）；`PostOut` 不输出 `user_id`。
- 所有权判断：`post.author_id != user.id` → `ApiError(403)`（基线比较 ORM 对象，等价）。
- `DELETE /posts/{id}` → `Response(status_code=204)`；`POST /posts` → 201 + `PostOut`。
- `GET /users/{user_id:int}/posts`：先查用户，不存在 → 404，再 `user.posts.select()` 分页（`timestamp` 降序）。
- `after` 解析：接受 `2021-01-01T00:00:00`、`...Z`、带微秒三种形式；解析失败 → `{"query": {"after": ["Not a valid datetime."]}}`（400）。
  `test_pagination_after_desc` 会把响应中的 `timestamp`（含微秒与 `Z`）原样回传，必须能往返。
- `paginate()` 最终版：升序/降序两套取数与计数条件、`limit` 截断、`offset` 边界（R-P02/R-P03），完整类型注解通过 `mypy --strict`。

### 4.5 测试清单

| 组 | 用例 |
|---|---|
| `TestPosts` | test_new_post, test_edit_post, test_delete_post, test_post_feed, test_permissions |
| `TestPagination` | test_pagination_default, test_pagination_page, test_pagination_last, test_pagination_invalid, test_pagination_custom_limit, test_pagination_large_per_page, test_pagination_offset_and_after, test_pagination_after_desc, test_pagination_after_asc |
| `TestContract`（追加） | A15 post_json_nested_author, A16 page_shape, test_post_url_relative, test_after_accepts_z_suffix |

### 4.6 门禁与 DoD

门禁命令同第 2.6 节。DoD：① 门禁全部达标；② 15 个移植用例同名通过（累计 44/44：42 同名 + 2 契约替代）；③ A15/A16 转绿；
④ 基线 `test_post_model.test_url` 的替代测试通过；⑤ 评审清单"分页"整组勾选。

### 4.7 风险与回退

- 风险：`group_by(Post)` 在 SQLite 下的实体查询与 `count` 子查询组合；`after` 带时区比较；嵌套 `UserOut` 在分页 `data[*].author` 中 `url` 注入遗漏。
  缓解：`TestPagination` 与契约测试覆盖 `data[*]` 元素；必要时用 `selectinload(Post.author)`（R-O08）。
- 回退：`git revert` 本批提交；A 批不受影响。

## 5. 收尾批：CLI、入口切换与全量回归

### 5.1 目标与范围

补齐运行周边：click CLI（`fake users/posts`、`db upgrade`）、复用既有迁移链的 Alembic 新环境、ASGI 入口运行手册、全量回归、文档与（经批准的）CI 工作流；
完成偏差表定稿与版本号定稿。**不在范围**：修改 `Dockerfile`/`Procfile`/`app.json`/`boot.sh`（只给出建议 diff，单独审批，见 5.4）。

### 5.2 文件清单

| 路径 | 职责 | 关键规则 |
|---|---|---|
| `fastapi_app/cli.py` | click 命令组：`fake users <N>`、`fake posts <N>`、`db upgrade` | R-O04 |
| `alembic-fastapi.ini` | `script_location = migrations_fastapi`、`version_locations = %(here)s/migrations/versions` | R-M12 |
| `migrations_fastapi/env.py` | 标准 Alembic 环境，`target_metadata = Base.metadata`，`render_as_batch=True, compare_type=True` | R-M12、R-T01 |
| `migrations_fastapi/script.py.mako` | 供未来 `revision --autogenerate` 使用（本批不生成 revision） | R-M12 |
| `tests_fastapi/test_cli.py` | `CliRunner` 冒烟：内存库上 `fake users 3`、`fake posts 5` 并断言计数 | R-Q08 |
| `README-FASTAPI.md` | 安装、运行、测试、门禁、入口切换、已知偏差索引 | 新文档 |
| `.github/workflows/fastapi.yml`（可选，需批准） | 新栈 CI；**不修改**基线 `tests.yml` | 第 6.2 节 |

### 5.3 实施步骤

1. `cli.py`：逻辑照搬 `api/fake.py`（Faker、每用户 0～5 个关注者、帖子随机归属与 `date_time_this_year()` 时间戳）；`db upgrade` 调用
   `alembic.config.main(argv=["upgrade", "head"])` 并指定 `-c alembic-fastapi.ini`（通过 `Config` 对象设置 `config_file_name`）。
2. Alembic 环境：在临时文件库上执行 `alembic -c alembic-fastapi.ini upgrade head`，断言 `alembic_version == '5adf634a5e8b'` 且
   表集合为 `{followers, posts, tokens, users}`；再用基线 `.venv` 对另一临时库执行 `flask db upgrade`，比对两库 `sqlite_master`（去掉名称随机部分）一致。
3. 入口切换手册（5.4）写入 `README-FASTAPI.md`。
4. 全量回归矩阵（5.5）全部通过后，移除契约测试中的 `xfail` 占位，偏差表定稿。
5. CI 工作流草案（6.2）单独提交审批。
6. 建议打 Tag `fastapi-v1.0-rc1`（由项目负责人决定）。

### 5.4 入口切换说明（运行手册，不改部署文件）

- 开发：`.venv-fastapi\Scripts\uvicorn fastapi_app.main:app --reload --port 5000`，访问 `http://localhost:5000/docs`。
- 生产：`.venv-fastapi\Scripts\uvicorn fastapi_app.main:app --host 0.0.0.0 --port 5000 --workers <N>`；环境变量与基线完全同名（附录 B），
  `DATABASE_URL` 指向同一数据库即可无缝切换（令牌存储、JWT 密钥、Cookie 名与路径均与基线一致，客户端无感）。
- 部署文件建议（**需单独审批后另提交**）：`Dockerfile` 基础镜像升至 `python:3.12-slim`，`COPY fastapi_app fastapi_app`、
  `COPY migrations migrations`、`COPY alembic-fastapi.ini migrations_fastapi`，`CMD uvicorn fastapi_app.main:app --host 0.0.0.0 --port 5000`；
  `Procfile` 改为 `web: uvicorn fastapi_app.main:app --host 0.0.0.0 --port $PORT`；`app.json` 的 `postdeploy` 改为
  `alembic -c alembic-fastapi.ini upgrade head && python -m fastapi_app.cli fake users 10 && python -m fastapi_app.cli fake posts 100`。
- 回退：切回 `gunicorn microblog:app`（基线代码未改动，随时可运行）。

### 5.5 全量回归矩阵

| # | 检查项 | 命令 / 方法 | 通过标准 |
|---|---|---|---|
| 1 | 基线套件 | `.venv\Scripts\python.exe -m pytest tests/ -p no:logging --cov=api --cov-branch` | 44 passed |
| 2 | 新套件 | `.venv-fastapi\Scripts\python.exe -m pytest tests_fastapi/` | 全部 passed，无 `xfail` |
| 3 | 覆盖率 | 同上 `--cov-report=term-missing` | 分支覆盖率 ≥ 95%（目标 100%） |
| 4 | 类型 | `mypy --strict --config-file mypy.ini fastapi_app tests_fastapi` | 0 errors |
| 5 | 风格 | `flake8 fastapi_app tests_fastapi` | 0 |
| 6 | `type: ignore` 纪律 | `grep -rn "type: ignore" fastapi_app tests_fastapi` | 仅含带码带注释行 |
| 7 | 只读清单 | `git diff --stat baseline-flask -- api tests requirements.txt requirements-dev.txt pyproject.toml tox.ini alembic.ini migrations config.py microblog.py .github/workflows/tests.yml` | 无输出 |
| 8 | 迁移链 | 5.3 第 2 步 | `alembic_version`、表集合、`sqlite_master` 一致 |
| 9 | CLI 冒烟 | `pytest tests_fastapi/test_cli.py` | passed |
| 10 | 契约完整性 | 对照规则书附录 A 逐条勾选 | 18 条样本全部有测试 |
| 11 | 偏差表 | 规则书第 12 章 | 每条偏差有评审意见 |
| 12 | 文档 | `README-FASTAPI.md` 与两份迁移文档版本号一致 | 一致 |

## 6. 门禁汇总与 CI 建议

### 6.1 每批通用门禁

```powershell
# 新栈
.venv-fastapi\Scripts\python.exe -m mypy --strict --config-file mypy.ini fastapi_app tests_fastapi
.venv-fastapi\Scripts\python.exe -m pytest tests_fastapi/
.venv-fastapi\Scripts\python.exe -m flake8 fastapi_app tests_fastapi
# 基线回归
.venv\Scripts\python.exe -m pytest tests/ -p no:logging --cov=api --cov-branch --cov-report=term-missing
# 只读清单保护
git diff --stat baseline-flask -- api tests requirements.txt requirements-dev.txt pyproject.toml tox.ini alembic.ini migrations config.py microblog.py
```

### 6.2 CI 建议（新增 `.github/workflows/fastapi.yml`，需批准；基线 `tests.yml` 不改）

- 作业 `fastapi-tests`：`ubuntu-latest` + Python 3.12 → `pip install -r requirements-fastapi.txt -r requirements-fastapi-dev.txt` → 6.1 的前三条命令
  （coverage 输出沿用 R-Q02 的 `--cov-report=xml:coverage.xml`，该文件名已被基线 `.gitignore` 忽略，不产生新的未忽略产物）。
- 作业 `baseline-tests`：与基线 `tests.yml` 的 `tests` 作业等价（只跑 `pytest tests/`），作为守门回归。
- 触发：`pull_request` 到 `feat/migrate-to-fastapi` 与 `main`；不改变现有 `build` 工作流。

## 7. 风险登记册

| ID | 风险 | 来源 | 影响 | 缓解 | 关联 |
|---|---|---|---|---|---|
| K-01 | APIFairy / Alchemical 为作者自研封装，无 FastAPI 对应物，需"去封装"重写 | 阶段 0 盘点 | 工作量最大、行为偏差主要来源 | 试点批先行；契约测试驱动 | R-A06/R-M05，批次 0 |
| K-02 | 契约细节（错误文案、`Z` 时间、Cookie、分页边界、相对 `url`、`WWW-Authenticate`）由测试隐式锁定 | 契约抓取 | 任一偏差即破坏基线用例 | 附录 A 样本 → `test_contract.py` | 第 7/8 章 |
| K-03 | 基线 schema 校验器与鉴权隐式耦合（`current_user()`） | 阶段 0 | 迁移时易遗漏唯一性/旧密码规则 | 移入服务层并显式传参 | R-S11/R-S12 |
| K-04 | 基线几乎无类型注解，`mypy --strict` 需从零补齐 | 阶段 0 | 门禁成本 | 规则第 9 章；存根策略 | R-T01～R-T08 |
| K-05 | 两套依赖并存期间版本漂移 | 阶段 0 | 行为差异 | 共用版本锁定对齐 | R-B10 |
| K-06 | 内存 SQLite 在线程池下每线程独立库 | 框架差异 | 测试随机失败 | `StaticPool` + `check_same_thread=False` | R-M07 |
| K-07 | httpx cookie jar 不回传 `Secure` Cookie | 框架差异 | 刷新令牌测试失败 | 测试手动 `Cookie:` 头（基线亦如此） | R-U08 |
| K-08 | 裸 `pytest`/`tox` 会同时收集两套测试 | 并存策略 | 误报失败 | 门禁命令显式路径 | R-Q03 |
| K-09 | `EmailStr` 与 marshmallow 邮箱语义可能不同 | 依赖差异 | 极端输入行为差异 | 契约测试；必要时自写校验并登记偏差 | R-S03 |
| K-10 | OAuth2 302 `Location` 编码差异（httpx `params=`） | 契约 | `test_oauth` 失败 | `urllib.parse.urlencode` | R-U10 |
| K-11 | 环境：GitHub 443 直连受限、PyPI 间歇失败 | 阶段 0 | 拉取/安装失败 | 镜像 + 官方 API 校验；pip 重试与镜像回退；记录于手册 | — |
| K-12 | Codely CLI 向工作区写入 `.codely-cli/` | 阶段 0 | `git status` 噪音、误提交 | `.git/info/exclude` 本地排除 | R-B08 |

## 8. 进度跟踪表

| 批次 | 步骤 | 状态 | 提交 / 备注 |
|---|---|---|---|
| 0 | 2.3-1 环境与依赖锁定 | ☐ | |
| 0 | 2.3-2 门禁命令可运行 | ☐ | |
| 0 | 2.3-3 配置与数据层 + 元数据契约 | ☐ | |
| 0 | 2.3-4 错误契约 | ☐ | |
| 0 | 2.3-5 鉴权与令牌服务 | ☐ | |
| 0 | 2.3-6 Schema/路由/邮件/OAuth2/工厂 | ☐ | |
| 0 | 2.3-7 移植 `TestTokens`（13） | ☐ | |
| 0 | 2.3-8 契约测试 | ☐ | |
| 0 | 2.3-9 门禁与评审 | ☐ | |
| A | 3.3-1 用户服务 + `TestUserService` | ☐ | |
| A | 3.3-2 双路由 + 转换器契约 | ☐ | |
| A | 3.3-3 `UserOut` url 注入 | ☐ | |
| A | 3.3-4 移植 `TestUsers`（9） | ☐ | |
| A | 3.3-5 字符串游标分页 | ☐ | |
| A | 3.3-6 门禁与评审 | ☐ | |
| B | 4.3-1 帖子 CRUD | ☐ | |
| B | 4.3-2 权限 403 | ☐ | |
| B | 4.3-3 feed 查询 | ☐ | |
| B | 4.3-4 日期时间分页 + `TestPagination`（9） | ☐ | |
| B | 4.3-5 `PostOut` 嵌套 + 契约 | ☐ | |
| B | 4.3-6 门禁与评审 | ☐ | |
| 收尾 | 5.3-1 CLI | ☐ | |
| 收尾 | 5.3-2 Alembic 环境与迁移链比对 | ☐ | |
| 收尾 | 5.3-3 入口切换手册 | ☐ | |
| 收尾 | 5.3-4 全量回归矩阵 | ☐ | |
| 收尾 | 5.3-5 CI 工作流（需批准） | ☐ | |
| 收尾 | 5.3-6 Tag（负责人决定） | ☐ | |

## 9. 命令速查（Windows PowerShell，仓库根目录执行）

```powershell
# 环境（批次 0 一次）
py -3.12 -m venv .venv-fastapi
.venv-fastapi\Scripts\python.exe -m pip install -r requirements-fastapi.txt -r requirements-fastapi-dev.txt
Add-Content .git\info\exclude "`n.venv-fastapi/`n.codely-cli/"
# 依赖重新锁定（修改 .in 后）
.venv-fastapi\Scripts\python.exe -m pip install pip-tools; .venv-fastapi\Scripts\python.exe -m piptools compile requirements-fastapi.in -o requirements-fastapi.txt
# 门禁（第 6.1 节）
.venv-fastapi\Scripts\python.exe -m mypy --strict --config-file mypy.ini fastapi_app tests_fastapi
.venv-fastapi\Scripts\python.exe -m pytest tests_fastapi/
.venv-fastapi\Scripts\python.exe -m flake8 fastapi_app tests_fastapi
.venv\Scripts\python.exe -m pytest tests/ -p no:logging --cov=api --cov-branch --cov-report=term-missing
# 运行
.venv-fastapi\Scripts\uvicorn fastapi_app.main:app --reload --port 5000
.venv-fastapi\Scripts\python.exe -m fastapi_app.cli fake users 10
.venv-fastapi\Scripts\python.exe -m fastapi_app.cli db upgrade
```

---
*MIGRATION_PLAN.md v1 草案结束。每完成一批，在第 8 章勾选状态并填写提交号；计划变更须同步更新版本号并通知评审者。*
