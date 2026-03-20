# vnFM Alpine VPC in a Box

This project builds with **docker** a lightweight mirror of subnets in a cloud VPC — public, private, and isolated — while providing a fast and flexible development workflow for frontend, backend, architecture, and data roles.

---

## Working Example Suite

The repository includes a **fully functional onboarding suite** to give your team something to build on quickly:

- **User Signup/Signin/Signout**: Lightweight example with manual verification via `admin.js`.
- **Upload Links**: Users can submit:
  - Title
  - URL
  - Description
  - Two images (front/back)
- **Front-to-Back Flow**: Demonstrates the flow through all subnet layers:
  - Frontend → Node.js → FastAPI → Postgres
- **Role-Oriented Testing**: Allows frontend, backend, API, and database roles to practice cohesion and workflow while interacting with a real application.

---

```
| Subnet / Layer  | Role / Responsibility      | Technology Stack   | Notes                        |
|-----------------|----------------------------|--------------------|------------------------------|
| Public Server   | Site Reliability Developer | Nginx (or similar) | Serves static to external    |
| Public Beta     | Frontend Developer         | React, Vite        | Hot reload, live development |
| Private Subnet  | Backend Developer          | Node.js, FastAPI   | Internal API connections     |
| Isolated Subnet | Data Developer             | Postgres, SQLModel | Persistent, model-driven     |
```