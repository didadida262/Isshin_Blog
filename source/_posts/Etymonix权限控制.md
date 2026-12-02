---
title: Etymonix权限控制
date: 2026-12-02 09:09:56
category:
---

# Etymonix 的登录注册：bcrypt、JWT，以及受保护路由

词根斩把鉴权从 Supabase 拆掉了，改成自建 FastAPI + Postgres。前端还是 React，部署在阿里云：Nginx 出静态页，`/api` 反代到容器里的 uvicorn。下面把登录注册实际怎么跑的记一下。

## 为啥换掉 Supabase

Supabase 前期够用，邮箱登录和 JWT 验签都能省事。但产品要自己管用户和会话：建表、哈希密码、发 token、路由层鉴权都收拢到业务后端，后面接进度、答题记录也更顺。继续挂着第三方 Auth，账号体系和业务库是割裂的。

所以这一版做了：`users` / `refresh_tokens` 两张表，注册登录接口，前端存双 token，以及统一的 `get_current_user` 依赖。

## 库里存什么

用户表很简单：`id`（UUID）、`email`（唯一）、`hashed_password`、`created_at`、`last_sign_in_at`。

没有明文密码字段。注册时走 passlib 的 bcrypt：

```python
pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

def hash_password(password: str) -> str:
    return pwd_context.hash(password)

def verify_password(plain: str, hashed: str) -> bool:
    return pwd_context.verify(plain, hashed)
```

登录就是查 email，再 `verify_password`。对不上直接 401，文案统一成 “Invalid email or password”，减少靠报错枚举邮箱的空间。注册冲突仍返回 409，这点以后可以再收紧。

## 注册 / 登录返回什么

成功后发两样：

1. **access_token**：JWT，HS256，payload 里有 `sub`（用户 id）、`email`、`exp`、`type=access`。默认 30 分钟过期。
2. **refresh_token**：两段 uuid hex 拼起来的随机串，默认 14 天。库里不存原文，只存 SHA256。

发 token 的逻辑大概是：

```python
def _issue_tokens(db, user):
    access = create_access_token(subject=str(user.id), extra={"email": user.email})
    refresh_raw = create_refresh_token_value()
    token_repo.create_refresh_token(
        db,
        user_id=user.id,
        token_hash=sha256(refresh_raw),
        expires_at=refresh_token_expires_at(),
    )
    return TokenResponse(access_token=access, refresh_token=refresh_raw)
```

access 打业务接口；refresh 换新的一对。刷新时把旧 refresh 标成 `revoked`，再发新的——简单轮转，不是无限复用同一条。

登出吊销当前 refresh；access 仍会活到过期（没做黑名单）。当前体量够用。

## 前端怎么接

前端没有搞复杂状态机。`authApi.ts` 里登录/注册成功后：

- `localStorage` 存 `etymonix_access_token` / `etymonix_refresh_token`
- `AuthContext` 再用 access 调一次 `/api/me` 拉用户信息
- 之后请求头带 `Authorization: Bearer <access>`

页面刷新时先用 access 调 `/me`；不行就拿 refresh 去 `/api/auth/refresh`；还不行就清本地 token，回到登录页。

线上前后端同域：浏览器访问站点根路径，API 用相对路径 `/api/...`，由 Nginx 反代到 `api:8000`。本地开发时 Vite 把 `/api` 代理出去，调用方式一样。

## 受保护路由

FastAPI 靠依赖注入。核心是 `get_current_user`：

1. 用 `HTTPBearer` 取 `Authorization`
2. 没有 Bearer → 401
3. `jwt.decode`，校验签名、过期、`type` 必须是 access
4. 用 `sub` 查库，用户不存在 → 401
5. 通过则返回 `User` 给路由

用法就一行：

```python
@router.get("/me")
def read_me(current_user: User = Depends(get_current_user)):
    return current_user
```

业务接口挂上 `Depends(get_current_user)` 即受保护。`/health`、登录注册不挂这个依赖。

密钥是部署时的 `SECRET_KEY`，放在 compose 的 `.env` 里，不上仓库。有次把整个 `deploy` 目录 zip 覆盖上去，把 `.env` 冲掉了，compose 直接报 `SECRET_KEY is missing`——配置和代码要分开传。

## 部署上踩过的坑

API 和 Postgres 都在 Docker 里。容器启动先跑 `alembic upgrade head`，再起 uvicorn，表结构跟迁移走。第一次在阿里云 build 镜像，`pip install` 走默认源很慢，后来 Dockerfile 改成阿里云 PyPI 源才正常。

本机 `.venv` 别跟着 SFTP 上传，小文件一堆又慢又没用，镜像里会自己装依赖。

## 还没做的

- access 吊销（登出后短窗口内仍可用）
- 刷新令牌按设备/数量限制
- 注册防刷、邮箱验证
- HTTPS（当前是公网 IP + 80）

眼下这条链路已经跑通：密码 bcrypt 入库，双 token 发会话，受保护路由统一验 Bearer，公网可以注册登录进站。后面把 chat、judge 迁过来，同样挂鉴权依赖就行。
