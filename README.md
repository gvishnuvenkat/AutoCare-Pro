# AutoCare Pro — Automobile Sales & Service Management System

A full-stack web application that digitizes an automobile dealership and service workshop — vehicle sales, test drives, service job cards, spare parts inventory and billing in one integrated portal.

Built as a college MERN Stack Development Laboratory project at Jerusalem College of Engineering, Chennai.

## Tech Stack

- **Frontend:** React.js, TypeScript, Vite, Tailwind CSS
- **Backend:** Node.js, Express.js, REST APIs
- **Database:** MongoDB with Mongoose
- **Authentication:** JSON Web Token (JWT) with bcrypt password hashing
- **Validation & HTTP:** Zod schema validation, Axios

## User Roles

Role-based access control for five roles:

- **Admin** — executive dashboard with sales/service analytics, inventory monitoring and user management
- **Sales Executive** — manage leads and enquiries, generate quotations, schedule test drives, process bookings
- **Service Advisor** — accept vehicles, create job cards with inspection notes and labour estimates, assign technicians
- **Technician** — update work-in-progress status, log spare parts used, submit completed job cards
- **Customer** — browse vehicle catalog, submit purchase enquiries, request test drives, book service appointments, view service history and invoices

## Key Features

- Secure registration and login with JWT authentication
- Vehicle catalog with specification filters (SUV, Sedan, Hatchback, Electric, Petrol, Diesel)
- Purchase enquiries and online test drive booking
- Service appointment booking and detailed workshop job cards
- Technician assignment and work progress tracking
- Spare parts inventory with stock levels and automatic deduction on job completion
- GST invoice generation for vehicle sales and service work
- Admin dashboard with revenue and workshop throughput metrics

## API Overview

| Method | Endpoint | Description | Access |
|---|---|---|---|
| POST | `/api/auth/register` | Register new customer account | Public |
| POST | `/api/auth/login` | Authenticate user and issue JWT token | Public |
| GET | `/api/auth/me` | Get current user profile | Private |
| GET | `/api/vehicles` | Vehicle catalog with search & filters | Public |
| POST | `/api/vehicles` | Add vehicle to inventory | Admin |
| POST | `/api/sales/enquiry` | Submit purchase enquiry | Private |
| POST | `/api/sales/test-drive` | Request test drive appointment | Customer |
| POST | `/api/service/job-card` | Create workshop job card | Service Advisor |
| PUT | `/api/technician/job-card/:id` | Update work progress & parts used | Technician |
| GET | `/api/inventory/spare-parts` | Spare parts with stock levels | Staff / Admin |

## Future Enhancements

- Mobile app for technicians with VIN barcode scanning
- WhatsApp/SMS service status notifications
- Online payments for service bills
- AI-based predictive maintenance from vehicle mileage and condition

## Author

**Vishnu V** — B.E. Computer Science and Engineering student, Jerusalem College of Engineering, Chennai.
GitHub: https://github.com/gvishnuvenkat · LinkedIn: https://www.linkedin.com/in/vishnuv1122
