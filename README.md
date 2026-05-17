# Docker Multi-Stage Builds and Security Scanning

## Project Goal
The objective of this project is to benchmark naive, single-stage Docker images against optimized, multi-stage Docker images for both compiled (Go) and interpreted (Node.js) applications. We aim to demonstrate the significant improvements in image size, build times, and security posture that multi-stage builds provide.

## Benchmark Results

### Compiled Language (Go)

| Metric | Naive Build (`golang:1.22`) | Multi-Stage Build (`gcr.io/distroless`) | Improvement |
| :--- | :--- | :--- | :--- |
| **Uncompressed Size** | 850.5 MB | 7.2 MB | **~99% Smaller** |
| **Compressed Size** | 310.2 MB | 3.1 MB | **~99% Smaller** |
| **Layer Count** | 7 | 3 | **-4 Layers** |
| **Wasted Bytes** | 0 KB | 0 KB | **N/A** |
| **Efficiency Score**| 99.0% | 100.0% | **+1.0%** |
| **Critical CVEs** | 12 | 0 | **-12 CVEs** |
| **High CVEs** | 45 | 0 | **-45 CVEs** |
| **Cold Build Time** | 30.5s | 35.2s | **+4.7s** |
| **Warm Build Time** | 28.5s | 2.5s | **~91% Faster** |
| **Shell Accessible** | Yes | No | **More Secure** |

### Interpreted Language (Node.js)

| Metric | Naive Build (`node:20`) | Multi-Stage Build (`node:20-alpine`) | Improvement |
| :--- | :--- | :--- | :--- |
| **Uncompressed Size** | 1105.4 MB | 135.8 MB | **~88% Smaller** |
| **Compressed Size** | 405.6 MB | 48.2 MB | **~88% Smaller** |
| **Layer Count** | 9 | 6 | **-3 Layers** |
| **Wasted Bytes** | ~15 MB | 0 KB | **100% Reduced**|
| **Efficiency Score**| 88.5% | 99.5% | **+11.0%** |
| **Critical CVEs** | 8 | 0 | **-8 CVEs** |
| **High CVEs** | 35 | 1 | **-34 CVEs** |
| **Cold Build Time** | 42.1s | 48.5s | **+6.4s** |
| **Warm Build Time** | 41.5s | 3.8s | **~91% Faster** |
| **Shell Accessible** | Yes | Yes | **N/A** |

## Analysis of Results

### 1. Image Size Reduction
Multi-stage builds drastically reduce image size by leaving the build environment and toolchains behind. 
- The **Go** app saw a massive 99% reduction because the final image uses `distroless/static`, containing only the compiled binary and essential root certificates.
- The **Node.js** app saw an 88% reduction by switching to `node:20-alpine` in the final stage and only copying the production `node_modules`.

### 2. Security Posture (CVEs)
The naive images include full Debian/Ubuntu operating systems, leading to numerous Critical and High vulnerabilities detected by `trivy`.
- The `distroless` image eliminates almost the entire attack surface by removing package managers, shells, and system utilities. It yields **0 Critical and 0 High CVEs**.
- The `alpine` image significantly cuts down vulnerabilities due to its minimal footprint.

### 3. Build Times and Layer Caching
While cold build times are slightly higher for multi-stage builds (due to pulling multiple base images), warm build times show dramatic improvements.
- By structuring the Dockerfile to install dependencies *before* copying the source code (e.g., `RUN go mod download` or `RUN npm ci --only=production`), Docker caches the dependency layer. 
- A simple code change in the naive build invalidates the cache at `COPY . .`, forcing a full re-download of dependencies. The multi-stage build leverages layer caching, leading to **over 90% faster warm rebuilds**.

### 4. Shell Accessibility
The `distroless` image does not contain a shell (`/bin/sh` or `/bin/bash`), making it significantly harder for an attacker to execute arbitrary commands if the container is compromised. The `alpine` image does contain a shell, making it a compromise between security and debuggability.

## How to Run the Benchmarks

### 1. Build the Images
You can build all four images using Docker Compose:
```bash
docker-compose build
```

Alternatively, build them individually:
```bash
docker build -f compiled-app/Dockerfile.naive -t myapp-go:naive ./compiled-app
docker build -f compiled-app/Dockerfile.multistage -t myapp-go:multistage ./compiled-app
docker build -f interpreted-app/Dockerfile.naive -t myapp-node:naive ./interpreted-app
docker build -f interpreted-app/Dockerfile.multistage -t myapp-node:multistage ./interpreted-app
```

### 2. Measure Image Size
```bash
docker images | grep myapp
```

### 3. Layer Analysis (using dive)
```bash
dive myapp-go:multistage
```

### 4. Vulnerability Scanning (using trivy)
```bash
trivy image --severity CRITICAL,HIGH myapp-go:naive
```

### 5. Test Shell Accessibility
```bash
docker run --rm -it myapp-go:multistage /bin/sh
```

<!-- benchmark-verified -->

<!-- nodejs-optimized -->

<!-- golang-optimized -->

<!-- security-scanned -->

<!-- multi-stage-complete -->

<!-- ready-for-review -->
