# Ankra Notes

A small notes API used to exercise the Ankra application flow end to end.

It is deliberately shaped like something a code-generation tool would emit and a
person would then push to GitHub without writing any Kubernetes YAML:

- **Needs a database.** `pg` against PostgreSQL, reading either `DATABASE_URL`
  or the discrete `PG*` variables. Ankra should detect this and propose one.
- **Needs a secret.** `PREVIEW_API_KEY` is a real third-party credential. The app
  degrades to "previews unavailable" without it rather than refusing to start,
  so a missing value shows up in the UI instead of as a crash loop.
- **Wants to be reachable.** It serves HTML on `/` and JSON under `/api`.
- **Has an honest readiness probe.** `/healthz` returns 503 until the database
  answers, so *started* and *serving* stay different facts.

There is intentionally no `.ankra/` directory: the point is to watch Ankra
generate the manifests itself.

## Deploy to Ankra

[Deploy Notes to Ankra](https://platform.ankra.app/next/deploy?repo=ankraio/ankra-notes) puts an Express notes API with PostgreSQL on your Ankra playground with a live HTTPS address. It needs no Git connection and nothing to type: the database password and the link preview key are generated for you. The deploy file is `.ankra/deploy.yaml` and its manifests are in `deploy/manifests/`; the image is public and pinned by digest. To change the code, fork the repository and add it to Ankra as an application.
