# TaskFlow – Project & Task Management System  

TaskFlow is a full-stack project management application designed to manage projects and tasks efficiently in a collaborative environment. It allows users to create projects, assign tasks, track progress, and manage access through secure APIs.

The application focuses on clean architecture, secure authentication, and a responsive user experience.

---

##  Features  

- JWT-based user authentication  
- Create, update, and delete projects  
- Task management within projects  
- Assign tasks to users  
- Track task status (pending, in progress, completed)  
- Filter tasks by status and assignee  
- View project-level task statistics  
- Secure role-based access control  

---

##  Tech Stack  

### Backend
- Java 17  
- Spring Boot  
- Spring Data JPA  
- Flyway  

### Frontend
- React (Vite)  
- TypeScript  
- TanStack Query  

### Database & DevOps
- PostgreSQL  
- Docker Compose  

---

##  Architecture  

The backend follows a layered architecture:

- **Controller Layer** → Handles HTTP requests  
- **Service Layer** → Contains business logic  
- **Repository Layer** → Manages database operations  

Key design decisions:
- Stateless authentication using JWT  
- Secure password hashing using BCrypt  
- Modular and scalable backend structure  
- Efficient frontend state management with caching  

---

##  Performance & UX  

- Optimistic UI updates for faster interaction  
- API response caching using TanStack Query  
- Pagination for handling large datasets  
- Smooth and responsive UI  

---
##  Demo Credentials  

Use the following accounts to test the application:

###  Test User  
- **Email:** test@example.com  
- **Password:** password123  

###  Demo User  
- **Email:** demo@example.com  
- **Password:** password123  

>  These accounts are seeded for testing and demonstration purposes only.
## 📡 API Reference  

### Authentication  
| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| POST | /auth/register | ❌ | Register a new user and return JWT |
| POST | /auth/login | ❌ | Authenticate user and return JWT |

---

### Project APIs  
| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| GET | /projects | ✅ | Get all accessible projects (paginated) |
| POST | /projects | ✅ | Create a new project |
| GET | /projects/{id} | ✅ | Get project details with tasks |
| PATCH | /projects/{id} | ✅ | Update project (owner only) |
| DELETE | /projects/{id} | ✅ | Delete project and its tasks |

---

### Task APIs  
| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| GET | /projects/{id}/tasks | ✅ | Get tasks (filterable, paginated) |
| POST | /projects/{id}/tasks | ✅ | Create a task |
| PATCH | /tasks/{id} | ✅ | Update task (project members) |
| DELETE | /tasks/{id} | ✅ | Delete task (creator or owner) |

---

### Analytics  
| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| GET | /projects/{id}/stats | ✅ | Get task statistics by status & assignee |

---

### Health Check  
| Method | Endpoint | Auth | Description |
|--------|---------|------|-------------|
| GET | /health | ❌ | Check API and database status |
