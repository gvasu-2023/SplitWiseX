# Deployment Plan — SplitWiseX

## 1. Target topology
- React static frontend on a managed static hosting platform.
- FastAPI backend on a managed Python hosting platform.
- PostgreSQL on a managed database service.
- Optional object storage for future receipt uploads.

Potential providers include Vercel for the frontend and a suitable managed Python/PostgreSQL provider for backend and database. Free-tier availability, sleeping behaviour, connection limits, storage, region, and current terms must be checked at deployment time.

## 2. Environment variables
Planned variables (names may be refined during implementation):
- `APP_ENV`
- `APP_SECRET_KEY`
- `DATABASE_URL`
- `CORS_ORIGINS`
- `ACCESS_TOKEN_EXPIRE_MINUTES`
- `FX_PROVIDER`
- `FX_API_KEY` (only if selected provider requires one)

Never commit real values. `.env.example` contains placeholders only.

## 3. Deployment sequence
1. Provision PostgreSQL.
2. Configure backend environment variables.
3. Run Alembic migrations.
4. Deploy backend.
5. Verify health and API docs.
6. Configure frontend API base URL.
7. Deploy frontend.
8. Configure exact CORS origins.
9. Run end-to-end smoke tests.
10. Verify logs and database connectivity.

## 4. Operational requirements
- HTTPS in production.
- Backups enabled where available.
- Database credentials restricted.
- Health endpoint.
- Controlled migrations.
- No secrets in frontend build variables unless explicitly public.
- No production debug mode.

## 5. Free-tier caveats
Free services may sleep, impose usage limits, change terms, or remove persistent resources. Do not rely on an ephemeral filesystem for user uploads or database storage. Confirm retention and backup behaviour before storing important user data.
