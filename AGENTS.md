# AGENTS.md - Agent Activity Log

This file tracks AI agent interactions and significant changes made to the repository.

---

## 📋 Repository Overview

This repository contains multiple MERN stack project specifications and documentation for internal practical exams. The projects demonstrate various full-stack development concepts including authentication, file uploads, QR code operations, image processing, and cloud storage integration.

---

## 🗂️ Project Documentation Files

### 1. **QR Code Generation & Scanning System**
- **Primary Documentation:** `README.md`, `MERN_QR_Code_Exam.md`
- **Description:** Full-stack MERN application for generating, scanning, and managing QR codes
- **Key Features:**
  - JWT-based user authentication (signup/login)
  - QR code generation for URLs or text using `qrcode` library
  - QR code scanning using device camera with `react-qr-reader`
  - History tracking with pagination and date range filtering
  - Download QR codes as images
  - Copy QR code content to clipboard
  - Email sharing functionality using Nodemailer
- **Tech Stack:** React (Vite), Material-UI, Node.js, Express, MongoDB, JWT, Nodemailer
- **API Endpoints:**
  - `POST /api/auth/signup` - User registration
  - `POST /api/auth/login` - User login
  - `POST /api/qrcodes/generate` - Generate new QR code
  - `GET /api/qrcodes` - Get all QR codes with pagination & filters
  - `DELETE /api/qrcodes/:id` - Delete QR code
  - `POST /api/qrcodes/:id/share` - Share via email

### 2. **Image Compression & Analytics App**
- **Documentation:** `Image_Compression_App.md`
- **Description:** Image optimization system with compression analytics
- **Key Features:**
  - Image upload and compression using Sharp
  - Analytics dashboard with Chart.js (size reduction %, compression stats)
  - Activity logging with Winston
  - Download compressed images
  - Optional: User-defined compression quality levels
  - Optional: JWT authentication
- **Tech Stack:** React (Vite), Tailwind CSS, Chart.js, Node.js, Express, MongoDB, Multer, Sharp, Winston
- **API Endpoints:**
  - `POST /api/images` - Upload & compress image
  - `GET /api/images` - Fetch uploaded images
  - `GET /api/images/:id/download` - Download compressed image
  - `GET /api/analytics` - Fetch compression statistics

### 3. **Image Gallery with Tags**
- **Documentation:** `README_Image_Gallery.md`
- **Description:** Image gallery application with tagging and filtering
- **Key Features:**
  - Image upload with titles and tags using Multer
  - Cloudinary integration for image hosting
  - Gallery grid view
  - Tag-based filtering
  - Optional: Delete functionality
- **Tech Stack:** React (Vite), Node.js, Express, MongoDB, Multer, Cloudinary
- **API Endpoints:**
  - `POST /api/images` - Upload image with tags
  - `GET /api/images` - Get all images
  - `GET /api/images?tag=yourTag` - Filter by tag
  - `DELETE /api/images/:id` - Delete image (optional)

### 4. **Resume Submission Portal**
- **Documentation:** `README_Resume_Submission.md`
- **Description:** Resume upload and management system
- **Key Features:**
  - PDF resume upload using Multer
  - Cloudinary storage for PDFs
  - Table view of all submissions
  - View/download resume links
  - Optional: Delete functionality with Cloudinary cleanup
- **Tech Stack:** React (Vite), Node.js, Express, MongoDB, Multer, Cloudinary
- **API Endpoints:**
  - `POST /api/resumes` - Submit resume
  - `GET /api/resumes` - Get all resumes
  - `DELETE /api/resumes/:id` - Delete resume (optional)

### 5. **Submission Guidelines**
- **Documentation:** `MERN_Submission_Guidelines.md`
- **Exam Rules:**
  - 2-hour time limit
  - Repository naming: `mern-[your-id]-[project-title]`
  - Submit via Google Classroom
  - No AI tools or code generators allowed
  - Only official documentation permitted
  - `.env` files must not be pushed (use `.env.example`)
  - Optional deployment to Render, Netlify, Vercel

---

## 📊 Repository Statistics

- **Total Documentation Files:** 6
- **Projects Documented:** 4 distinct MERN applications
- **Last Major Update:** 8 months ago (initial repository setup)
- **Package Manager:** npm
- **Primary Stack:** MERN (MongoDB, Express, React with Vite, Node.js)

---

## 🔄 Recent Activity

### Initial Repository Setup (8 months ago)
- **Commit:** `aa13dff - Add files via upload`
- **Changes:**
  - Added all project documentation files
  - Created comprehensive README files for each project
  - Established exam guidelines and submission rules
  - Added `package-lock.json` for dependency management
  
**Files Added:**
- `Image_Compression_App.md` (118 lines)
- `MERN_QR_Code_Exam.md` (129 lines)
- `MERN_Submission_Guidelines.md` (42 lines)
- `README.md` (104 lines)
- `README_Image_Gallery.md` (116 lines)
- `README_Resume_Submission.md` (115 lines)
- `package-lock.json` (6 lines)

**Total Additions:** 630 lines of documentation

---

## 🎯 Common Patterns Across Projects

### Backend Technologies
- **Runtime:** Node.js with Express framework
- **Database:** MongoDB with Mongoose ODM
- **Authentication:** JWT (JSON Web Tokens)
- **File Handling:** Multer middleware
- **Cloud Storage:** Cloudinary (for images and PDFs)

### Frontend Technologies
- **Framework:** React 18+ with Vite build tool
- **HTTP Client:** Axios
- **UI Libraries:** Material-UI (QR Code app), Tailwind CSS (Compression app)
- **Specialized Libraries:** 
  - `qrcode` for QR generation
  - `react-qr-reader` for QR scanning
  - `Chart.js` for analytics visualization

### Development Best Practices
- Environment variable management (`.env.example` pattern)
- Separate client/server folder structure
- RESTful API design
- Error logging (Winston in compression app)
- Optional deployment instructions

---

## 🚀 Deployment Options Mentioned

- **Backend:** Render, Heroku
- **Frontend:** Netlify, Vercel
- **Database:** MongoDB Atlas (implied)

---

## 📝 Notes

- This repository serves as exam specification documentation rather than containing actual implementation code
- All projects follow a 2-hour time constraint format
- Projects are designed for educational assessment in MERN stack development
- Focus on practical, real-world application patterns (auth, file upload, data visualization, etc.)

---

## 🤖 Agent Sessions

### Session 1 - AGENTS.md Creation
- **Date:** 2025-11-15
- **Agent:** Continue CLI Agent
- **Task:** Create initial AGENTS.md file based on repository analysis
- **Actions Taken:**
  1. Verified AGENTS.md did not exist in repository
  2. Analyzed git commit history (1 commit, 8 months old)
  3. Read all documentation files to understand repository structure
  4. Created comprehensive AGENTS.md documenting all projects and guidelines
- **Files Analyzed:**
  - README.md
  - MERN_QR_Code_Exam.md
  - MERN_Submission_Guidelines.md
  - Image_Compression_App.md
  - README_Image_Gallery.md
  - README_Resume_Submission.md
- **Outcome:** Initial AGENTS.md created with full repository documentation

---

*This file is automatically maintained by AI agents to track repository changes and improvements.*
