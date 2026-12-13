# SwiftTrack – Package Tracking Application

## About the Project

SwiftTrack is a package tracking application developed as part of our Software Engineering coursework.

The application has three main parts:

- **Frontend:** An Angular application that users interact with.
- **Backend:** A FastAPI application that handles requests and communicates with the database.
- **Database:** PostgreSQL, which stores the application data.

In Phase 2, we focused on running the application using Podman and Podman Compose. In Phase 3, we deployed the application to OpenShift and made it accessible through a public URL.

## Technologies Used

- Angular
- Python and FastAPI
- PostgreSQL
- Nginx
- Podman
- Podman Compose
- OpenShift and Kubernetes
- Git and GitHub

## Project Structure

- `Backend/` – Backend source code and Containerfile.
- `Frontend/` – Angular source code, Nginx configuration, and Containerfile.
- `Database/` – Database Containerfile.
- `openshift/` – YAML files used for the OpenShift deployment.
- `compose.yaml` – Configuration for running the application with Podman Compose.
- `.env.example` – Example environment variables.

## Docker Hub Images

The application images are available on Docker Hub:

- Backend: `docker.io/danieloo2/swifttrack-backend:latest`
- Frontend: `docker.io/danieloo2/swifttrack-frontend`
- Database: `docker.io/danieloo2/swifttrack-database:latest`

---

## Phase 2 – Running with Podman

### Requirements

Before running the application, make sure you have installed:

- Podman
- Python
- podman-compose

Install Podman Compose using:

```bash
pip install podman-compose
```

### Running the Application

First, create the network and database volume:

```bash
podman network create swifttrack-network
podman volume create swifttrack-db-data
```

Create the required secrets:

```bash
podman secret create db_password ./secrets/db_password.txt
podman secret create jwt_secret ./secrets/jwt_secret.txt
```

Make sure the secret files exist on your computer before running these commands.

### Using Podman Compose

To start the application:

```bash
podman-compose up -d
```

To check the running containers:

```bash
podman-compose ps
```

To stop the application:

```bash
podman-compose down
```

Once the containers are running, open:

`http://localhost:8080`

The backend API documentation is available at:

`http://localhost:8000/docs`

---

## Phase 3 – Running on OpenShift

For Phase 3, we deployed the same application on OpenShift. Instead of running everything locally, OpenShift manages the frontend, backend, and database as separate deployments.

### What We Used

- An OpenShift Developer Sandbox account.
- OpenShift CLI (`oc`).
- Podman.
- Git.
- Docker Hub.

### OpenShift Configuration

All deployment configuration files are stored in the `openshift/` folder:

| File | What it does |
|---|---|
| `database.yaml` | Creates the PostgreSQL database, its Service, and persistent storage. |
| `backend.yaml` | Deploys the FastAPI backend and creates its Service. |
| `frontend.yaml` | Deploys the Angular frontend and creates its Service. |
| `route.yaml` | Exposes the frontend through a public HTTPS URL. |

We also created an OpenShift Secret called `swifttrack-secrets` to store the database password and JWT secret.

### Deploying the Application

First, log in to OpenShift using the CLI:

```bash
oc login --server=<OPENSHIFT_API_URL> --token=<YOUR_TOKEN>
```

Select the project:

```bash
oc project danielooo2-dev
```

Create the Secret if it does not already exist:

```bash
oc create secret generic swifttrack-secrets --from-file=db_password=./secrets/db_password.txt --from-file=jwt_secret=./secrets/jwt_secret.txt
```

The secret files must contain the credentials required by the application. Keep them private and never upload them to GitHub.

Apply the YAML files from the project root:

```bash
oc apply -f openshift/database.yaml
oc apply -f openshift/backend.yaml
oc apply -f openshift/frontend.yaml
oc apply -f openshift/route.yaml
```

### Checking the Deployment

To check whether the application components are running:

```bash
oc get pods
```

To see the Services:

```bash
oc get services
```

To check database storage:

```bash
oc get pvc
```

To get the public Route:

```bash
oc get route
```

### Accessing SwiftTrack

The deployed application is available here:

https://swifttrack-danielooo2-dev.apps.rm1.0a51.p1.openshiftapps.com

The frontend is exposed publicly through the Route, while the backend and database communicate through internal OpenShift Services.

### Testing

We checked that all three application components were running successfully. We also verified that the backend could connect to PostgreSQL and that the frontend was accessible through the public Route.

The YAML files can be validated without applying changes using:

```bash
oc apply --dry-run=server -f openshift/
```

---

## A Few Security Notes

- Don't upload passwords, JWT secrets, API tokens, or the `secrets/` folder to GitHub.
- Keep local `.env` files private.
- OpenShift Secrets are used to provide sensitive values to the application.
- The database uses a PersistentVolumeClaim so its data is not lost when the database Pod restarts.
