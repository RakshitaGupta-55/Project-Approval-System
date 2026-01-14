# Project Approval System

**Project Approval System** is a Laravel-based application that allows users to submit projects and admins to review, approve, or reject them. It features role-based access, dynamic dashboards with charts, email notifications, and a modern, responsive UI optimized for desktops, tablets, and mobile devices.

---

## Features

- **User Roles:** Separate admin and user access for secure management.  
- **Project Submission:** Users can submit new projects with details and attachments.  
- **Approval / Rejection:** Admins can approve or reject projects with comments.  
- **Dashboard & Charts:** Dynamic project statistics with charts and filters.  
- **Email Notifications:** Automatic email alerts on project submission and status updates.  
- **Search & Filters:** Easy navigation and filtering of projects.  
- **Modern UI/UX:** Clean, responsive, and interactive interface using Bootstrap and JavaScript.  

---

## Technology Stack

- **Backend:** Laravel 10, PHP 8.2  
- **Frontend:** HTML5, CSS3, Bootstrap 5, JavaScript  
- **Database:** MySQL  
- **Email & Queues:** Laravel Mail and Queue system  
- **Optional:** NPM for frontend asset management  

---

## Installation / Usage

1. Clone the repository:  
   ```bash
   git clone https://github.com/your-username/project-approval-system.git
Navigate to the project folder:

bash
Copy code
cd project-approval-system
Copy .env.example to .env and configure database & mail settings.

Install dependencies:

bash
Copy code
composer install
npm install
Generate application key:

bash
Copy code
php artisan key:generate
Run migrations:

bash
Copy code
php artisan migrate
Serve the application:

bash
Copy code
php artisan serve
Open http://localhost:8000 in your browser to access the system.

Project Structure
plaintext
Copy code
project-approval-system/
│
├── app/                # Laravel application logic (Controllers, Models)
├── bootstrap/          # Laravel bootstrap files
├── config/             # Configuration files
├── database/
│   ├── migrations/     # Database migrations
│   └── seeders/        # Database seeders
├── public/
│   ├── css/            # CSS files
│   ├── js/             # JS files
│   └── images/         # Project images / assets
├── resources/
│   ├── views/          # Blade templates for UI
│   └── lang/           # Language files
├── routes/             # Web & API routes
├── storage/            # Logs, cache, and uploads
└── vendor/             # Composer dependencies (not pushed to GitHub)
How to Contribute
Fork the repository.

Create a new branch:

bash
Copy code
git checkout -b feature-name
Make your changes and commit:

bash
Copy code
git commit -m "Add feature"
Push to the branch:

bash
Copy code
git push origin feature-name
Open a pull request for review.

Author
Rakshita Gupta
Email: codingmasters55@gmail.com
Phone: 8418099980

License
This project is licensed under the MIT License. See the LICENSE file for details.
