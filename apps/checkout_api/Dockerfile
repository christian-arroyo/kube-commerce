# --- Builder Stage ---
FROM python:3.14-slim AS builder
COPY --from=ghcr.io/astral-sh/uv:0.13.15 /uv /uvx /bin/

# Use the system Python, skip dev dependencies, precompile bytecode,
# and copy (not hardlink) packages so the venv is portable across stages
ENV UV_PYTHON_DOWNLOADS=0 \
    UV_NO_DEV=1 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy

WORKDIR /app

# Layer 1: dependencies only. Rebuilds only when pyproject.toml or uv.lock change
COPY pyproject.toml uv.lock ./
# Install dependencies in venv, --locked installs exact versions in uv.lock
# --no-install-project does not install project, only dependencies
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked --no-install-project

# Layer 2: project source. Rebuilds on any code change, but dependencies stay cached
COPY . .
RUN --mount=type=cache,target=/root/.cache/uv \
    uv sync --locked


# --- Final Stage ---
FROM python:3.14-slim

# Flush logs immediately so a crash never swallows output
ENV PYTHONUNBUFFERED=1 \
    PATH="/app/.venv/bin:$PATH"

RUN groupadd -g 1000 fastapigroup && \
    useradd -m -u 1000 -g fastapigroup fastapiuser

WORKDIR /app
# The venv from the builder, plus only the application source (not tests, .git, etc.)
COPY --from=builder /app/.venv /app/.venv
COPY apps ./apps

USER fastapiuser
EXPOSE 8000

# Run the application using uvicorn
CMD ["uvicorn", "apps.checkout_api.main:app", "--host", "0.0.0.0", "--port", "8000"]