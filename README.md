# 🎓 EduManage – School Management System

A web application developed with **Laravel 12** for comprehensive school management, including students, academic records, grades, payments, attendance, timetables, and complaints.

The application provides dedicated dashboards based on user roles: Administrator, School Administration, Teacher, and Parent.

---

## 🚀 Tech Stack

| Technology | Version / Purpose |
|---|---|
| Laravel | 12 |
| PHP | 8.3 |
| Blade | User Interface |
| Laravel Breeze | Authentication |
| Tailwind CSS | 4 |
| Vite | Frontend Asset Compilation |
| PostgreSQL | 16 |
| Docker & Docker Compose | Containerization |
| Nginx | Web Server |
| OCR | Academic Report Import and Text Extraction |

---

## 📋 Prerequisites

Before installing the project, make sure you have:

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Docker Compose.
- [Composer](https://getcomposer.org/).
- PHP 8.2 or later (if installing PHP dependencies on the host machine).
- [Node.js](https://nodejs.org/) and npm.

**Note:** The application container uses PHP 8.3. The Composer scaffold allows PHP 8.2 or later.

---

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/BahaEddineBenKhalifa/gestion-scolaire.git
```

Navigate to the project directory:

```bash
cd gestion-scolaire
```

### 2. Configure the Environment

Create the `.env` file only if it does not already exist:

```powershell
if (-not (Test-Path .env)) {
    Copy-Item .env.example .env
}
```

Check the PostgreSQL settings and replace the example local password before using the application outside your development machine.

### 3. Install Dependencies

```bash
composer install
npm install
npm run build
```

### 4. Configure and Start Docker

Validate the Docker Compose configuration:

```bash
docker compose config
```

Start the containers:

```bash
docker compose up -d
```

Check the container status:

```bash
docker compose ps
```

### 5. Generate the Application Key

If `APP_KEY` is empty, generate it:

```bash
docker compose exec app php artisan key:generate
```

Restart the application container:

```bash
docker compose restart app
```

Do not regenerate an application key that is already in use.

### 6. Run Database Migrations and Seeders

```bash
docker compose exec app php artisan migrate --seed
```

This command creates the database tables and inserts demonstration data.

### 7. Access the Application

Open your browser and visit:

**http://localhost:8080/login**

---

## 👥 Demo Accounts

After running the seeders, the following demonstration accounts are available in the local development environment.

**Default password:** `password`

| Role | Email Address |
|---|---|
| Administrator | admin@ecole.test |
| School Administration | scolarite@ecole.test |
| Teacher | maitre@ecole.test |
| Parent | parent@ecole.test |
| Additional Parent | parent2@ecole.test |

The additional parent account allows you to test data isolation between different families.

The seeder also generates demonstration data, including academic years, classes, subjects, students, teaching assignments, timetables, attendance records, grades, payment schedules, payments, and complaints.

⚠️ **Important:** These credentials are intended for local development only. `SchoolDemoSeeder` refuses to run in environments other than `local` and `testing`. Change the passwords before any real-world use.

---

## ✨ Main Features

### 🔹 Administrator Dashboard

- User management.
- Class and subject management.
- Academic year management.
- Student management.
- Teaching assignment management.

### 🔹 School Administration Dashboard

- Payment management.
- Payment validation and rejection.
- Academic report import using OCR.
- Verification and validation of extracted grades.
- Complaint management.
- Timetable management.

### 🔹 Teacher Dashboard

- View teaching schedules.
- Attendance management.
- Grade entry and management.
- Complaint management.

### 🔹 Parent Dashboard

- View children's information.
- Access validated grades.
- View timetables.
- Track attendance.
- View payment information.
- Submit and track complaints.

### 🔐 Security and Access Control

- Authentication using Laravel Breeze.
- Role-based access control.
- Route protection using Middleware.
- Data isolation between families.
- Teachers can only access their assigned teaching activities.
- Parents can only view validated grades.

---

## 🤖 OCR Service Configuration

The application uses a configurable HTTP OCR service to extract grades from academic report documents.

Configure the following variables in your `.env` file:

```env
OCR_SERVICE_URL=http://host.docker.internal:8090/v1/extractions
OCR_API_KEY=
OCR_SERVICE_TIMEOUT=300
```

### OCR Workflow

1. School Administration uploads a PDF, JPG, or PNG file.
2. The OCR service extracts information from the academic report.
3. Extracted student identifiers are matched against the students' registration numbers.
4. Import results are displayed for review.
5. Each extracted grade can be checked and corrected if necessary.
6. Grades remain pending until explicitly validated.

Unknown elements, special markers, and extraction errors remain available for review within the import batch.

**Notes:**
- `OCR_API_KEY` is optional.
- The `X-Api-Key` header is sent only when an API key is configured.
- The timeout is specified in seconds.
- The default URL allows the Laravel container to communicate with an OCR service running on the Windows host machine.

---

## 🧪 Testing and Code Quality

Run Laravel tests:

```bash
php artisan test
```

Check code formatting using Laravel Pint:

```bash
vendor/bin/pint --test
```

Build frontend assets:

```bash
npm run build
```

OCR tests use `Http::fake` and do not require a connection to the actual OCR service.

Laravel tests use SQLite in-memory and do not migrate or seed the PostgreSQL database configured in `.env`.

---

## 🐳 Docker Configuration

| Variable | Description | Default Value |
|---|---|---|
| `APP_HTTP_PORT` | Local Nginx HTTP port | 8080 |
| `DB_FORWARD_PORT` | PostgreSQL host port | 5432 |

Within the Docker Compose network, Laravel connects to PostgreSQL using:

- Host: `postgres`
- Port: `5432`

### Stop the Containers

```bash
docker compose down
```

This command preserves PostgreSQL data in the `postgres_data` volume.

⚠️ To also delete the database volume and its data:

```bash
docker compose down -v
```

Use this command only when you explicitly want to remove the database data.

---

## 📁 Project Structure

```text
gestion-scolaire/
│
├── app/
│   ├── Http/
│   │   ├── Controllers/
│   │   └── Middleware/
│   └── Models/
│
├── bootstrap/
├── config/
├── database/
│   ├── migrations/
│   ├── seeders/
│   └── factories/
│
├── public/
├── resources/
│   ├── views/
│   ├── css/
│   └── js/
│
├── routes/
│   └── web.php
│
├── tests/
├── docker/
├── docker-compose.yml
├── Dockerfile
├── .env.example
└── README.md
```

---

## 👨‍💻 Author

**Baha Eddine Ben Khalifa**

GitHub: [BahaEddineBenKhalifa](https://github.com/BahaEddineBenKhalifa)

---

## 📄 License

This project was developed for educational and demonstration purposes.
