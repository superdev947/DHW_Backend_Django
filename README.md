# DHW Backend Django

A Django-based backend application for managing member records with basic CRUD operations.

## Project Overview

This is a Django web application that provides a simple member management system. It allows users to create, read, update, and delete member records with basic information such as first name and last name.

## Features

- View all members
- Add new members
- Update existing member information
- Delete members
- Template-based rendering using Django templates

## Project Structure

```
.
├── manage.py              # Django's command-line utility for administrative tasks
├── db.sqlite3            # SQLite database file
├── members/             # Main application directory
│   ├── models.py       # Contains Members model
│   ├── views.py        # View functions for CRUD operations
│   ├── urls.py         # URL configurations
│   ├── admin.py        # Admin interface configurations
│   └── templates/      # HTML templates
│       └── myfirst.html
└── myworld/            # Project settings directory
    ├── settings.py     # Project settings
    ├── urls.py         # Project URL configurations
    ├── wsgi.py         # WSGI configurations
    └── asgi.py         # ASGI configurations
```

## Technology Stack

- Python
- Django
- SQLite
- HTML

## Setup Instructions

1. Clone the repository:
```bash
git clone https://github.com/StormyTalents/DHW_Backend_Django.git
cd DHW_Backend_Django
```

2. Create and activate a virtual environment (recommended):
```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

3. Install required dependencies:
```bash
pip install django
```

4. Run database migrations:
```bash
python manage.py migrate
```

5. Start the development server:
```bash
python manage.py runserver
```

The application will be available at `http://127.0.0.1:8000/`

## API Endpoints

- `GET /` - View all members
- `POST /addrecord/` - Add a new member
- `POST /update/<id>` - Update member information
- `GET /delete/<id>` - Delete a member

## Models

### Members
- `firstname` (CharField): First name of the member
- `lastname` (CharField): Last name of the member

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Author

StormyTalents

## Support

For support, please open an issue in the GitHub repository.