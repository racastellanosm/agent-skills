# Container Image & IaC Security Guide (Aqua Trivy)

This reference covers auditing `Dockerfile` definitions, `docker-compose.yml` topologies, Infrastructure-as-Code (IaC) manifests, and built container images using **Aqua Trivy** inside ephemeral Docker containers.

---

## 1. Infrastructure-as-Code (IaC) & Dockerfile Configuration Audit

Scans all `Dockerfile*`, `docker-compose*.yml`, Kubernetes manifests, and Terraform files for security misconfigurations (e.g., running as `root`, exposing sensitive ports, missing healthchecks, excessive Linux capabilities, unpinned tags):

```bash
docker run --rm --pull=always -v "$(pwd):/src:ro" aquasec/trivy:latest \
  config --severity CRITICAL,HIGH,MEDIUM /src
```

### Key Dockerfile Hardening Checklist
When reviewing Trivy config output alongside the project's `Dockerfile`s, verify these architectural invariants:
1. **Multi-Stage Isolation:** Build toolchains, compilers, and devDependencies remain in `builder` stages and are never copied into the final production stage.
2. **Distroless or Minimal Production Base:** Production stages use `distroless`, `scratch`, or minimal hardened `-alpine` images without package managers or interactive shells (`/bin/sh`).
3. **Explicit Non-Root Execution:** Every production stage declares a non-root user (`USER 1000:1000` or `USER nonroot:nonroot`).
4. **Deterministic Image Tags:** Base images avoid floating `:latest` tags and pin explicit versions or SHA-256 digests.
5. **Zero Secrets in Build Layers:** No private keys, `.env` files, or credentials are passed via `ENV` or `ARG` into image layers (`.dockerignore` excludes `.env*`, `.git`, `.build`).

---

## 2. Built Container Image Vulnerability Scanning

To inspect the actual OS packages (`apk`, `dpkg`, `glibc`, `openssl`, `libcrypto`) and bundled application dependencies inside a locally built Docker image **without mounting the host Docker socket**, export the image as a tarball and mount it read-only (`:ro`) into the ephemeral Trivy container:

### List Project Images First
```bash
docker images --format "table {{.Repository}}\t{{.Tag}}\t{{.ID}}\t{{.Size}}"
```

### Scan Specific Local Image for OS & Library CVEs
```bash
docker save "<image-name:tag>" -o /tmp/image.tar && \
docker run --rm --pull=always \
  -v /tmp/image.tar:/tmp/image.tar:ro \
  aquasec/trivy:latest image \
  --scanners vuln \
  --severity CRITICAL,HIGH,MEDIUM \
  --input /tmp/image.tar && \
rm -f /tmp/image.tar
```

### Scan Remote Base Runtime Images Directly (e.g. Bun, Node, Postgres, Caddy)
You can audit upstream base images directly without any local socket or tarball:
```bash
docker run --rm --pull=always \
  aquasec/trivy:latest image \
  --severity CRITICAL,HIGH \
  oven/bun:1.4-distroless
```

---

## 3. Caching Trivy Vulnerability DB (Faster Repeated Scans)

When scanning multiple local images in a single audit session, mount a persistent Docker volume (`trivy-cache`) alongside the read-only image tarball so Trivy downloads the vulnerability database only once:

```bash
docker save "<image-name:tag>" -o /tmp/image.tar && \
docker run --rm --pull=always \
  -v /tmp/image.tar:/tmp/image.tar:ro \
  -v trivy-cache:/root/.cache/ \
  aquasec/trivy:latest image \
  --severity CRITICAL,HIGH \
  --input /tmp/image.tar && \
rm -f /tmp/image.tar
```
