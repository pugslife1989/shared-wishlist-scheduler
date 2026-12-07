# Shared Wishlist & Date Scheduler

A self-hosted web app for saving food spots and activity links, choosing a date to visit, getting calendar reminders, and logging photo memories after the outing.

Live site: https://wishlist.dplex.net

## Problem & Solution

- **Problem:** My wife and I constantly share links to food spots and activities we want to try, but they get buried in chat history and we forget to go.
- **Solution:** Save the link in a shared list, pick a category and a **Date to visit**, sync the reminder to our calendars, then mark it as visited and upload photos.

## Features

- Username and password login
- Multiple lists per user
- Share a list with another user by username
- Formal roles:
  - **Admin** can manage all users and lists
  - **Owner** can rename, share, and delete their own list
  - **Member** can add and edit places in a shared list
- Admin pages for user management and list management, with search
- Date to visit is a required field
- Per-list calendar feed with reminders 3 days and 1 day before the visit
- Photo uploads for visited places, with gallery view
- Link preview fetching for title and thumbnail where the source site allows it
- Installable PWA for phone home screen use

## Tech Stack

- **Backend:** Python 3.12, Flask, Gunicorn
- **Database:** MariaDB
- **Storage:** Kubernetes PersistentVolumeClaim for uploaded photos
- **Container:** Docker
- **Orchestration:** Kubernetes (K3s) on a homelab VM
- **Ingress / networking:** Traefik Ingress, Cloudflare Tunnel
- **CI:** GitHub Actions
- **CD / GitOps:** Argo CD
- **Security scanning:** Gitleaks for secrets, Trivy for container image vulnerabilities
- **Monitoring:** Prometheus and Grafana

## Architecture

```text
User browser
    |
Cloudflare Tunnel
    |
Traefik Ingress on K3s
    |
Wishlist Flask app (3 replicas)
    |
MariaDB + photo PVC
```

The live app runs on K3s. The older homelab Docker Compose setup is kept only as rollback/history and is not the live deployment.

## CI/CD

GitHub Actions CI runs on pushes and pull requests to `main`:

1. Checkout with full Git history
2. Gitleaks secret scan
3. Python setup and syntax check
4. Docker image build
5. Trivy image vulnerability scan
6. Smoke test against a MariaDB service container
7. On push to `main`, build and push the image to Docker Hub with `latest` and commit SHA tags
8. Update the Kubernetes Deployment image to the new SHA tag

Argo CD watches the `k8s/wishlist/` folder in this repository and syncs the Kubernetes manifests to the K3s cluster.

Jenkins was used earlier for CI learning and is now paused. GitHub Actions and Argo CD are the current CI/CD path.

## Backup and Restore

A backup script on the K3s node dumps the MariaDB database to a `.sql` file and archives the uploaded photos. Old backups are kept for 7 days.

The backup was restore-tested into a separate test database, and the restored row counts matched the live database. The photo archive was also extracted and compared with the live photos.

## Monitoring

Prometheus and Grafana are installed in the cluster with Helm using the kube-prometheus-stack chart.

Grafana dashboards are used to check node and pod CPU/memory usage over time. For example, the wishlist pods use about 50 MiB memory each and MariaDB uses about 132 MiB, based on the dashboard check on 7 Dec 2026.

Alertmanager is not enabled yet. Alerts for critical CPU/memory usage are a next step.

## Security Notes

- Database passwords and app secrets are stored in Kubernetes Secrets, not in Git.
- Gitleaks scans the repository history for accidentally committed secrets.
- Trivy scans the Docker image for known vulnerabilities.
- The app uses role checks for Admin, Owner, and Member actions.

## Also Practised

The same app was also deployed to Azure Container Apps with Azure Database for MySQL using Terraform in a sandbox environment for practice. The live site remains on K3s.

## Roadmap

- Add CPU/memory resource requests and limits for wishlist and MariaDB based on Grafana usage data
- Set up alerts for critical usage
- Put monitoring configuration under GitOps
- Offsite backup copy
- Email verification and email notifications
- Money spent per place and budget planning
