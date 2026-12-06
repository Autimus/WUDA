# WUDA

WUDA is a Django polls application for the *Deployment and Maintenance of Available Applications* course. Users can view polls and vote; administrators can create questions and choices.

The project packages the application in a Docker image and runs it alongside a PostgreSQL database. GitHub Actions builds and checks the environment when changes are pushed to `master` or proposed in a pull request.

## Requirements

- Docker Engine and Docker Compose
- Git

## Run locally

Clone the repository and create a local configuration file:

```bash
git clone https://github.com/Autimus/WUDA.git
cd WUDA
cp .env.example .env
```

The example values are for local demonstration only. Keep `.env` private; it is excluded from Git and the Docker build context. If you already have an `.env`, keep your existing file instead of overwriting it.

Build and start the application and database:

```bash
docker compose up --build -d
docker compose ps
```

Open [the polls page](http://localhost:8001/polls/). A new database has no polls yet. To add some, create an administrator account:

```bash
docker compose exec web python manage.py createsuperuser
```

Sign in at [the admin panel](http://localhost:8001/admin/), add a question and choices, then return to the polls page to vote.

To view application logs or stop the containers:

```bash
docker compose logs -f web
docker compose down
```

Database data remains in the `postgres_data` Docker volume after `down`. The command `docker compose down -v` also removes the volume and its data. PostgreSQL initializes its user and password when the volume is first created; changing the password in `.env` alone does not update an existing database.

## Run on Kubernetes

The Helm chart installs the published Django image and one PostgreSQL instance. PostgreSQL uses a persistent volume claim. Django runs database migrations before starting Gunicorn.

Use a cluster with a default storage class and have kubectl, Helm and OpenSSL available. The commands below use the `docker-desktop` context. Substitute your own context if you use a different cluster.

```bash
k() { kubectl --context docker-desktop -n wuda "$@"; }
kubectl --context docker-desktop create namespace wuda \
  --dry-run=client -o yaml | kubectl --context docker-desktop apply -f -

if ! k get secret wuda-secrets >/dev/null 2>&1; then
  (
    set -e -o pipefail
    db_password="$(openssl rand -hex 24)"
    django_key="$(openssl rand -hex 32)"
    printf 'POSTGRES_PASSWORD=%s\nDJANGO_SECRET_KEY=%s\n' \
      "$db_password" "$django_key" |
      k create secret generic wuda-secrets --from-env-file=/dev/stdin
  )
fi

helm lint deploy/wuda
helm upgrade --install wuda deploy/wuda \
  --kube-context docker-desktop -n wuda --wait --timeout 5m
k get pods,svc,pvc
```

In `deploy/wuda/values.yaml`, set the image tag, public application settings and database options. Keep secret values in `wuda-secrets`. PostgreSQL initializes its password when the volume is first created.

For the demo, create a Django admin account once and start a local port forward.

```bash
k exec -it deployment/wuda-web -- python manage.py createsuperuser
k port-forward svc/wuda-web 8002:8000
```

Open [the admin panel](http://127.0.0.1:8002/admin/), create a published poll with two choices, then [vote and check the result](http://127.0.0.1:8002/polls/). Keep the port-forward terminal open during the demo.

## How it works

- **Django** implements the polls application.
- **Gunicorn** serves Django over HTTP; **WhiteNoise** serves collected static files.
- **PostgreSQL** stores application data in a Docker volume.
- **Docker Compose** starts the database, waits for it to become ready, runs Django migrations, and starts the web server. The web service is available on `localhost:8001`.
- **`.env`** supplies local Django and PostgreSQL settings. `POSTGRES_HOST` and `POSTGRES_PORT` are configured for communication between the Compose services.

## Continuous integration

On pushes and pull requests targeting `master`, GitHub Actions checks out the code, copies `.env.example` to `.env`, builds and starts the Compose services, runs Django's configuration check and migrations, and removes the CI containers and volume. It also runs Ruff to lint the Python code and Django tests against PostgreSQL. A separate publishing workflow pushes the Django image to GitHub Container Registry with a short commit tag and the `latest` tag.

The example configuration is intended for local use and CI, not a production deployment. A real deployment requires its own strong secrets, appropriate host settings, HTTPS, and a security review.
