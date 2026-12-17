ARG UV_VERSION=0.13.16
# No digest pin here: a digest overrides the tag, so UV_VERSION (passed from
# mise.toml by `mise run docker` and CI) would silently stop having any effect.
FROM ghcr.io/astral-sh/uv:${UV_VERSION} AS uv

FROM python:3.15-alpine@sha256:93eab76ffab2e66f6de1d23462282416ab6f0d99938f18d5f2d2ba4fc3845b23 AS builder
COPY --from=uv /uv /uvx /bin/
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy UV_PYTHON_DOWNLOADS=0
WORKDIR /app

COPY pyproject.toml uv.lock README.md ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --no-install-project --frozen --no-dev

COPY src ./src
COPY alembic ./alembic
COPY alembic.ini ./
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --frozen --no-dev

FROM python:3.15-alpine@sha256:93eab76ffab2e66f6de1d23462282416ab6f0d99938f18d5f2d2ba4fc3845b23 AS runtime
# /data/uploads exists in the image and belongs to app, so the named volume mounted
# there is initialised with that owner instead of root. The base image's pip is
# unused at runtime (deps come from the venv) and only adds scan findings (#49).
# apk upgrade pulls Alpine security fixes the pinned base image doesn't have yet.
RUN apk upgrade --no-cache \
    && addgroup -S app && adduser -S -G app -h /app -H app \
    && mkdir -p /data/uploads && chown app:app /data/uploads \
    && python -m pip uninstall --yes --root-user-action=ignore pip
WORKDIR /app
COPY --from=builder --chown=app:app /app /app
ENV PATH="/app/.venv/bin:$PATH" PYTHONUNBUFFERED=1
USER app
EXPOSE 8000
CMD ["fastapi", "run", "src/giftmanager/main.py", "--host", "0.0.0.0", "--port", "8000", "--proxy-headers"]