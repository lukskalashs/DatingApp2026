# DatingApp

A full-stack social and dating platform featuring real-time messaging, live online presence tracking, and cloud-based photo management.

🔗 **Live Demo:** [http://dating-app-2026.runasp.net/]

---

## 🚀 Key Features

* **Real-Time Chat & Presence:** Instant messaging and live online/offline user status tracking powered by **SignalR**.
* **Photo Management:** Scalable photo uploads, optimization, and cloud storage integrated via **Cloudinary**.
* **Optimized Performance:** Fast load times and reduced server load using **client-side caching**.
* **Containerized Database:** Reproducible **SQL Server** environment managed with **Docker** for seamless local-to-production parity.
* **Automated Deployment:** End-to-end **CI/CD pipelines** automatically building and deploying updates to **Microsoft Azure** later to **Vercel and Render** via Git.

---

## 🛠️ Tech Stack

* **Frontend:** Angular, TypeScript, SignalR Client
* **Backend:** ASP.NET Core Web API, Entity Framework Core, SignalR
* **Database:** Microsoft SQL Server (Containerized via Docker)
* **Cloud & DevOps:** Microsoft Azure, Cloudinary, Git CI/CD

---

## 💻 Quick Start

1. **Start SQL Server in Docker:**
   ```bash
   docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourPassword123!" -p 1433:1433 -d ://microsoft.com
   ```

2. **Configure & Run Backend (`/API`):**
   * Add your **SQL Connection String**, **TokenKey**, and **Cloudinary** credentials to `appsettings.Development.json`.
   * Run migrations and start the API:
     ```bash
     dotnet ef database update
     dotnet run
     ```

3. **Run Frontend (`/client`):**
   ```bash
   npm install
   ng serve
   ```
