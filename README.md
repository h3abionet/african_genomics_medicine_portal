# African Genomic Precision Medicine Portal

This is the African Genomic Medicine Portal that provides information about African genomics and variation with regards to pharmacology and disease.

## Quick Start

### Prerequisites

- Docker and Docker Compose installed
- Git

### Clone the Repository
```bash
git clone https://github.com/h3abionet/african_genomics_medicine_portal.git
cd african_genomics_medicine_portal
```

### Environment Setup

Create a `.env` file with your database credentials:
```bash
cp .env.example .env
# Edit .env with your credentials
```

Required environment variables:
```env
# Database settings
DB_NAME=database-name
DB_USER=db-user
DB_PASS=db-pass
DB_PORT=port_number
SECRET_KEY=django-secret-key

# CSRF settings
CSRF_TRUSTED_ORIGINS=https://domain-name.org

# Host settings
ALLOWED_HOSTS=domain-name.org
SITE_DOMAINS=domain-name.org
```

---

## Development Environment

Development mode features hot-reloading and runs on port 8000.

### Start Services
```bash
docker compose -f docker-compose-dev.yml up -d
```

### Run Migrations
```bash
docker exec agmp_django_dev python manage.py makemigrations
docker exec agmp_django_dev python manage.py migrate
```

### Create Superuser
```bash
docker exec -it agmp_django_dev python manage.py createsuperuser
```

### Load Data
```bash
docker exec agmp_django_dev python manage.py load_data
```

### Quality Control Check
```bash
docker exec agmp_django_dev python manage.py quality_control
```

### Generate ERD Diagram
```bash
docker exec agmp_django_dev python manage.py graph_models agmp_app -g -o agmp_app_erd.png
```

### View Logs
```bash
docker logs -f agmp_django_dev
docker logs -f agmp_postgres_dev
```

### Restart Services
```bash
docker compose -f docker-compose-dev.yml restart
```

### Stop Services
```bash
docker compose -f docker-compose-dev.yml down
```

**Access the app:** http://localhost:8000

---

## Production Environment

Production mode uses Gunicorn with Nginx and runs on port 8080.

### Start Services
```bash
docker compose -f docker-compose-prod.yml up -d
```

### Run Migrations
```bash
docker exec agmp_django python manage.py makemigrations
docker exec agmp_django python manage.py migrate
```

### Create Superuser
```bash
docker exec -it agmp_django python manage.py createsuperuser
```

### Load Data
```bash
docker exec agmp_django python manage.py load_data
```

### Quality Control Check
```bash
docker exec agmp_django python manage.py quality_control
```

### Generate ERD Diagram
```bash
docker exec agmp_django python manage.py graph_models agmp_app -g -o agmp_app_erd.png
```

### View Logs
```bash
docker logs -f agmp_django
docker logs -f agmp_postgres
docker logs -f agmp_nginx
```

### Restart Services
```bash
docker compose -f docker-compose-prod.yml restart
```

### Stop Services
```bash
docker compose -f docker-compose-prod.yml down
```

**Access the app:** http://localhost:8080 (or your configured domain)

---

## Running Both Environments Simultaneously

Dev and prod can run together on the same machine using different ports and container names:

| Environment | URL | Containers |
|-------------|-----|------------|
| Development | http://localhost:8000 | `agmp_*_dev` |
| Production  | http://localhost:8080 (or domain) | `agmp_*` |

```bash
# Start both
docker compose -f docker-compose-dev.yml up -d
docker compose -f docker-compose-prod.yml up -d

# Stop both
docker compose -f docker-compose-dev.yml down
docker compose -f docker-compose-prod.yml down
```

---

## Running without Docker (Local Development)

### Creating a Virtual Environment

#### Using conda
```bash
conda create --name env_pm python=3.12
conda activate env_pm
pip install -r requirements.txt
```

#### Using virtualenv
```bash
virtualenv -p python3 env_pm
source env_pm/bin/activate
pip install -r requirements.txt
```

### Running the Application
```bash
python manage.py makemigrations agmp_app
python manage.py migrate
python manage.py runserver
```

---

## Project Structure
```
├── docker-compose-dev.yml    # Development Docker configuration
├── docker-compose-prod.yml   # Production Docker configuration
├── nginx/
│   └── config.d/
│       └── local.conf        # Nginx config for production
├── Dockerfile                # Django application Dockerfile
├── .env                      # Environment variables
└── agmp_app/                 # Main application
    └── management/
        └── commands/
            └── load_data.py  # Data import script
```

## Import Script Notes

1. The import script exists in `agmp_app/management/commands/load_data.py`
2. The script imports:
   - `first_import_job_run.csv`
   - `second_import_job_run.xlsx`
3. The import script selects the column name instead of the column number

## Other Project Files

1. ERDs, data wrangling scripts, csv files: [Google Drive](https://drive.google.com/drive/u/0/folders/17vzyy3QGL466uH5uxAXDXiCySe3rZD36)
2. Recent csv files: [Google Drive](https://drive.google.com/drive/folders/1QO1YDZQV2mj7_mwrUWxg9HZ3xKahNzqL)

---

## Troubleshooting

### View Container Logs

**Development:**
```bash
docker logs -f agmp_django_dev
docker logs -f agmp_postgres_dev
```

**Production:**
```bash
docker logs -f agmp_django
docker logs -f agmp_postgres
docker logs -f agmp_nginx
```

### Restart Services

**Development:**
```bash
docker compose -f docker-compose-dev.yml restart
```

**Production:**
```bash
docker compose -f docker-compose-prod.yml restart
```

---

## Learning Resources

### Free Resources

- [Python Tutorial for Beginners - CoreyMS](https://www.youtube.com/watch?v=YYXdXT2l-Gg&list=PL-osiE80TeTskrapNbzXhwoFUiLCjGgY7)
- [Python Django Tutorial: Full-Featured Web App - CoreyMS](https://www.youtube.com/watch?v=UmljXZIypDc&list=PL-osiE80TeTtoQCKZ03TU5fNfx2UY6U4p)
- [Django ORM if you already know SQL](https://amitness.com/2018/10/django-orm-for-sql-users/)

### Paid Resources

- [William Vincent](https://wsvincent.com/)
- [Docker and Kubernetes: The Complete Guide - Udemy](https://www.udemy.com/course/docker-and-kubernetes-the-complete-guide/)