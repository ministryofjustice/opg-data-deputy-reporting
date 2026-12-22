ARG FUNCTION_DIR=/function

FROM python:3.14.11-alpine3.24@sha256:648478d95d4e8bc6962522ad90027fbef3ffce2cfe17f964138dfab8f2c5b6c7 AS base

# TODO Remove this once alpine upgrade available as it patches a vulnerability
RUN apk update && \
    apk add --upgrade "zlib==1.4-r0" && \
    apk add --upgrade "sqlite-libs>=3.54.1-r0" "busybox>=1.37.0-r35" "busybox-binsh>=1.37.0-r35" "ssl_client>=1.37.0-r35"

RUN apk add --no-cache \
    libstdc++ \
    elfutils-dev

FROM base AS builder

RUN apk add --no-cache \
    build-base \
    libtool \
    autoconf \
    automake \
    cmake \
    libcurl

COPY --from=ghcr.io/astral-sh/uv@sha256:32a7bb39b496babbd997b0a39a4d66c126bdaf5661b302bf6f06abda8deca6ff \
    /uv /uvx /usr/local/bin/

WORKDIR /build

COPY requirements/pyproject.toml .
COPY requirements/uv.lock .

RUN uv export --locked -o requirements.txt

RUN pip wheel \
    --wheel-dir /wheels \
    -r requirements.txt

FROM base AS runtime

ARG FUNCTION_DIR

WORKDIR ${FUNCTION_DIR}

COPY requirements/pyproject.toml /tmp/
COPY requirements/uv.lock /tmp/

COPY --from=builder /build/requirements.txt /tmp/
COPY --from=builder /wheels /wheels

RUN mkdir -p ${FUNCTION_DIR} && \
    pip install \
        --no-cache-dir \
        --no-index \
        --find-links=/wheels \
        --target ${FUNCTION_DIR} \
        -r /tmp/requirements.txt && \
    rm -rf /wheels /tmp/*

COPY functions/documents/app ./app

ENTRYPOINT ["python", "-m", "awslambdaric"]
CMD ["app.docs.lambda_handler"]