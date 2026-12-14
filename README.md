# zeabur-builder-go-demo

A small Go HTTP service that [Zeabur Builder](https://github.com/zeabur-oss/builder) builds on GitHub Actions and publishes to GHCR.

- `GET /` returns a JSON greeting.
- `GET /healthz` returns `ok`.
- The service listens on `PORT` (default `8080`).

`.github/workflows/publish.yml` runs `go vet` and `go test`, then builds the `Dockerfile` with Builder v0.3.7 and publishes `ghcr.io/pan93412/zeabur-builder-go-demo`. A last job pulls the image by digest and calls both endpoints.
