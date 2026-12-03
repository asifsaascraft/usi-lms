# USI eLearning Backend

**USI eLearning Backend** is a RESTful API application built using Node.js, Express.js, and MongoDB. It powers the USI eLearning platform and provides backend services for administrators, users, webinars, courses, conferences, registrations, sessions, quizzes, feedback, and other eLearning functionalities.

The application follows a modular backend architecture with separate models, controllers, routes, middlewares, and utility functions.

The backend is deployed on **AWS Lightsail** and is maintained as a production application.

---

## 🚀 Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express.js 5 | Backend framework |
| MongoDB | NoSQL database |
| Mongoose | MongoDB ODM |
| JWT | Authentication and authorization |
| bcryptjs | Password hashing |
| AWS S3 | File and document storage |
| AWS SDK v3 | AWS service integration |
| ZeptoMail | Transactional email services |
| SMS Gateway | OTP-based SMS notifications |
| Razorpay | Payment gateway integration |
| Multer | File upload handling |
| Multer-S3 | Direct file uploads to AWS S3 |
| Axios | HTTP requests |
| Helmet | HTTP security headers |
| CORS | Cross-origin resource sharing |
| Morgan | HTTP request logging |
| Express Rate Limit | API rate limiting |
| Express Validator | Request validation |
| Moment Timezone | Timezone management |

---

## ✨ Key Features

### 1. Authentication & User Management
- Admin and user management.
- User registration and profile management.
- OTP-based login functionality.
- Password hashing using bcryptjs.
- JWT-based authentication.
- Password reset functionality.
- User approval and status management.
- Profile picture and document management.

### 2. Webinar Management
- Webinar creation and management.
- Webinar registration.
- Webinar attendance management.
- Webinar email notifications.
- Webinar settings management.

### 3. Course Management
- Course creation and management.
- Course registration.
- Course modules and weekly categories.
- Module comments and discussions.
- Asked questions and Q&A management.

### 4. Conference Management
- Conference creation and management.
- Conference registration.
- Speaker management.
- Speaker assignment.
- Hall and track management.
- Session and topic management.
- Meeting and summary management.
- Speaker analytics.

### 5. Quiz Management
- Quiz creation and management.
- Quiz submission.
- Quiz-related API operations.

### 6. Feedback Management
- Feedback management.
- Feedback submission.
- Public feedback submission.
- Feedback email notifications.

### 7. Additional Features
- Disclaimer management.
- Support management.
- Flyer management.
- Faculty invitation management.
- Topic comments and discussions.
- File uploads and document management.

---

## 🛠️ Project Structure

The project follows a modular architecture.

```text
usi-backend/
│
├── config/
│   ├── db.js
│   ├── dns.js
│   └── s3.js
│
├── controllers/
│   ├── adminController.js
│   ├── userController.js
│   ├── webinarController.js
│   ├── courseController.js
│   ├── conferenceController.js
│   └── ...
│
├── middlewares/
│   ├── authMiddleware.js
│   ├── errorHandler.js
│   └── ...
│
├── models/
│   ├── User.js
│   ├── Webinar.js
│   ├── Course.js
│   ├── Conference.js
│   └── ...
│
├── routes/
│   ├── adminRoutes.js
│   ├── userRoutes.js
│   ├── webinarRoutes.js
│   ├── courseRoutes.js
│   ├── conferenceRoutes.js
│   └── ...
│
├── utils/
│   ├── sendEmail.js
│   ├── sendOtpSMS.js
│   └── ...
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

---

## ⚙️ Installation & Setup

### Prerequisites

Make sure you have the following installed:

- Node.js
- npm
- MongoDB (local or MongoDB Atlas)
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/asifsaascraft/usi-lms
```

### 2. Navigate to the Project Directory

```bash
cd usi-backend
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory.

```env
# Server Configuration
PORT=5000

# MongoDB Configuration
MONGO_URI=your_mongodb_connection_string

# Frontend URLs
ADMIN_FRONTEND_URL=your_admin_frontend_url
USER_FRONTEND_URL=your_user_frontend_url

# JWT Configuration
JWT_SECRET=your_jwt_secret
JWT_REFRESH_SECRET=your_jwt_refresh_secret

# AWS S3 Configuration
AWS_REGION=your_aws_region
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
AWS_BUCKET_NAME=your_s3_bucket_name

# ZeptoMail Configuration
ZEPTO_URL=your_zeptomail_api_url
ZEPTO_TOKEN=your_zeptomail_api_token
ZEPTO_FROM=your_verified_sender_email

# SMS Gateway Configuration
SMS_GATEWAY_URL=your_sms_gateway_url
SMS_GATEWAY_API_KEY=your_sms_gateway_api_key
SMS_GATEWAY_SENDER_ID=your_sender_id
SMS_GATEWAY_ROUTE=your_sms_route
SMS_GATEWAY_ENTITY_ID=your_entity_id
SMS_GATEWAY_TEMPLATE_ID=your_template_id
```

**Important:** The environment variables above are based on the configurations shared and the integrations used by the project. Additional variables may be required by other modules. Check the respective configuration files before deployment.

Never commit your `.env` file or expose API keys, database credentials, AWS credentials, or JWT secrets in your GitHub repository.

### 5. Run the Application

**Development Mode**

```bash
npm run dev
```

**Production Mode**

```bash
npm start
```

The server will start on the configured port.

Default port:

```text
http://localhost:5000
```

---

## 📡 API Routes

All APIs are organized under the `/api` prefix.

| Module | Base Route |
|---|---|
| Admin | `/api/admin` |
| Users | `/api/users` |
| Webinars | `/api` |
| Courses | `/api` |
| Conferences | `/api` |
| Disclaimers | `/api` |
| Speakers | `/api` |
| Speaker Assignments | `/api` |
| Meetings | `/api` |
| Summaries | `/api` |
| Webinar Registrations | `/api` |
| Webinar Attendance | `/api` |
| Webinar Emails | `/api` |
| Webinar Settings | `/api` |
| Course Registrations | `/api` |
| Conference Registrations | `/api` |
| Halls | `/api` |
| Tracks | `/api` |
| Sessions | `/api` |
| Topics | `/api` |
| Topic Comments | `/api` |
| Week Categories | `/api` |
| Course Modules | `/api` |
| Comments | `/api` |
| Asked Questions | `/api` |
| Module Comments | `/api` |
| Asked Q&A | `/api` |
| Feedback | `/api` |
| Send Feedback | `/api` |
| Public Feedback | `/api` |
| Quizzes | `/api` |
| Quiz Submissions | `/api` |
| Speaker Analytics | `/api` |
| Support | `/api` |
| Flyers | `/api` |
| Faculty Invitations | `/api/faculty-invitations` |

**Note:** Individual endpoint paths and HTTP methods are defined in their respective route files.

---

## 🔐 Security

The application implements multiple security mechanisms:

- Helmet for HTTP security headers.
- CORS configuration to control allowed frontend origins.
- JWT-based authentication.
- Password hashing using bcryptjs.
- Cookie parsing for refresh token handling.
- Express Rate Limit for API request protection.
- Request validation using Express Validator.
- Environment-based configuration for sensitive credentials.

---

## ☁️ Third-Party Integrations

### AWS S3
Used for storing uploaded files and documents through AWS SDK v3.

### ZeptoMail
Used for sending transactional emails and template-based email notifications.

### SMS Gateway
Integrated for sending OTP-based SMS notifications.

### Razorpay
Payment gateway dependency for payment-related functionality.

---

## 🖥️ Production Deployment

The backend application is deployed on **AWS Lightsail**.

Production deployment includes:

- AWS Lightsail server infrastructure.
- Node.js application runtime.
- MongoDB database connectivity.
- AWS S3 integration for file storage.
- Environment-based production configuration.
- Production API hosting.

The production server configuration and credentials are maintained separately and are not included in this repository.

---

## 📜 Available NPM Scripts

| Command | Description |
|---|---|
| `npm install` | Install project dependencies |
| `npm run dev` | Start the application in development mode using Nodemon |
| `npm start` | Start the application in production mode |

---

## 🩺 Health Check

The backend provides a root endpoint to verify server availability.

**Endpoint:**

```http
GET /
```

**Response:**

```text
USI eLearning Backend by SaaScraft Studio (India) Pvt. Ltd.
```

---

## 👨‍💻 Development & Maintenance

This backend application is developed and maintained by **SaaScraft Studio (India) Pvt. Ltd.**

The project is structured to support modular development, maintainability, and future feature enhancements.

---

## 📄 License

This project is proprietary software. Unauthorized copying, distribution, modification, or commercial use is not permitted without appropriate authorization.
