# Both stages start from Chainguard's Wolfi base: glibc, few packages, patched
# daily. The venv is built against the libc and the Python that run it.
# The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS builder

# git fetches mini-transit-simulation, a git dependency. uv and git stay in
# this stage. The wheels of pyproj, shapely and pyogrio bring their own PROJ,
# GEOS and GDAL: the image needs no system packages for them.
RUN apk add --no-cache python-3.12 uv git

WORKDIR /app
# The venv is outside /app: uvicorn --reload watches /app.
ENV UV_COMPILE_BYTECODE=1 UV_LINK_MODE=copy \
    UV_PYTHON=/usr/bin/python3.12 UV_PYTHON_DOWNLOADS=never \
    UV_PROJECT_ENVIRONMENT=/opt/venv

# uv.lock gives the versions. The app itself runs from /app.
COPY uv.lock pyproject.toml /app/
RUN uv sync --frozen --no-dev --no-install-project

# Runtime: Python only, no uv, no pip, no git.
FROM cgr.dev/chainguard/wolfi-base:latest@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063

RUN apk upgrade --no-cache && apk add --no-cache python-3.12

COPY --from=builder /opt/venv /opt/venv

WORKDIR /app
COPY start.sh /app/
COPY api /app/api

# The app writes simulation results to /app/simulation_results.
RUN mkdir /app/simulation_results && chown 65532:65532 /app/simulation_results

# The nonroot user of the image, numeric so that runAsNonRoot can check it.
USER 65532:65532
ENV PATH="/opt/venv/bin:$PATH" PYTHONUNBUFFERED=1
EXPOSE 8000

ENTRYPOINT ["sh", "start.sh"]
