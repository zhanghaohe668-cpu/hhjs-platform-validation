# syntax=docker/dockerfile:1
# Fixed official Rust image; Debian 13 supplies Python 3.13 (project minimum: 3.12).
FROM rust:1.100.0-slim-trixie@sha256:24516ae4487ab804e3db145c93f7240e58e225587ab9b7c62ea31a218727bf67 AS toolchain

RUN apt-get update \
    && apt-get install -y --no-install-recommends build-essential ca-certificates git python3 \
    && rm -rf /var/lib/apt/lists/* \
    && rustup component add rustfmt clippy rust-docs \
    && python3 -c 'import sys; assert sys.version_info >= (3, 12)'

ENV PYTHON=python3 PYTHONUTF8=1 CARGO_TERM_COLOR=never
WORKDIR /workspace

# The default image also works from a competition source archive without .git.
# Full source-identity verification uses the toolchain stage with a clean checkout.
FROM toolchain AS executable
COPY Cargo.toml Cargo.lock rust-toolchain.toml ./
COPY crates/ ./crates/
COPY examples/ ./examples/
COPY LICENSE LICENSE-DOCS THIRD_PARTY_NOTICES.md ./
COPY licenses/ ./licenses/
COPY docs/licensing.md docs/unicode-data.md ./docs/
COPY scripts/release_licenses.py ./scripts/
RUN python3 - <<'PY'
from pathlib import Path
from scripts.release_licenses import source_notices, toolchain_notices

notices = source_notices(Path('.'))
notices.update(toolchain_notices())
for name, content in notices.items():
    destination = Path(name)
    destination.parent.mkdir(parents=True, exist_ok=True)
    destination.write_bytes(content)
print(f'Verified and installed {len(notices)} license files')
PY
RUN cargo build --release --locked \
    && ./target/release/hhjs run examples/runtime-demo.js \
    && ./target/release/hhjs agent-demo examples/agent-sandbox-demo.js

USER 65534:65534
ENTRYPOINT ["/workspace/target/release/hhjs"]
CMD ["run", "/workspace/examples/runtime-demo.js"]
