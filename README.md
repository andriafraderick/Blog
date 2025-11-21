# 📝 Django Blog Application

A full-featured blog application built with Django and Bootstrap 5. Users can create, read, update, and delete blog posts with authentication and authorization.

## 🌟 Features

- **User Authentication**: Register, login, and logout functionality
- **CRUD Operations**: Create, read, update, and delete blog posts
- **Authorization**: Users can only edit/delete their own posts
- **Responsive Design**: Bootstrap 5 for mobile-friendly interface
- **Admin Panel**: Django admin interface for easy content management
- **Rich UI**: Modern card-based layout with hover effects
- **Flash Messages**: User feedback for all actions
- **Timestamps**: Track post creation and update times

## 🚀 Quick Start

### Prerequisites

- Python 3.8 or higher
- pip (Python package installer)
- Virtual environment (recommended)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/andriafraderick/Blog
cd blog_project
```

2. **Create and activate virtual environment**
```bash
# On Windows
python -m venv venv
venv\Scripts\activate

# On macOS/Linux
python3 -m venv venv
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install django
```

4. **Apply migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Create a superuser (admin)**
```bash
python manage.py createsuperuser
```
Set username, email, and password.

6. **Run the development server**
```bash
python manage.py runserver
```

7. **Access the application**
- Main site: http://127.0.0.1:8000/
- Admin panel: http://127.0.0.1:8000/admin/

## 📁 Project Structure

```
blog_project/
├── blog_project/
│   ├── __init__.py
│   ├── settings.py          # Project settings
│   ├── urls.py              # Main URL configuration
│   ├── asgi.py
│   └── wsgi.py
├── blog_app/
│   ├── migrations/
│   ├── templates/
│   │   └── blog_app/
│   │       ├── base.html              # Base template
│   │       ├── home.html              # Homepage/post list
│   │       ├── post_detail.html       # Single post view
│   │       ├── post_form.html         # Create/edit form
│   │       ├── post_confirm_delete.html
│   │       ├── register.html          # User registration
│   │       └── login.html             # User login
│   ├── __init__.py
│   ├── admin.py             # Admin panel configuration
│   ├── apps.py
│   ├── forms.py             # Django forms
│   ├── models.py            # Database models
│   ├── urls.py              # App URL configuration
│   ├── views.py             # View functions
│   └── tests.py
├── db.sqlite3               # SQLite database
├── manage.py                # Django management script
└── README.md
```

## 🎯 Usage

### For Regular Users

1. **Register an Account**
   - Click "Register" in the navigation bar
   - Fill in username and password
   - You'll be automatically logged in

2. **Create a Blog Post**
   - Click "New Post" (visible when logged in)
   - Enter title and content
   - Click "Save Post"

3. **View Posts**
   - Homepage displays all posts
   - Click "Read More" to view full post

4. **Edit Your Posts**
   - Open your post
   - Click "Edit Post" (only visible for your posts)
   - Make changes and save

5. **Delete Your Posts**
   - Open your post
   - Click "Delete Post"
   - Confirm deletion

### For Administrators

1. **Access Admin Panel**
   - Navigate to http://127.0.0.1:8000/admin/
   - Login with superuser credentials

2. **Manage Content**
   - View all posts
   - Edit/delete any post
   - Manage users
   - View post statistics

## 🗄️ Database Schema

### BlogPost Model
| Field | Type | Description |
|-------|------|-------------|
| id | Integer | Primary key (auto) |
| title | CharField(200) | Post title |
| content | TextField | Post content |
| author | ForeignKey | User who created post |
| created_at | DateTimeField | Creation timestamp |
| updated_at | DateTimeField | Last update timestamp |

## 🔒 Security Features

- **CSRF Protection**: All forms include CSRF tokens
- **Authentication Required**: Only logged-in users can create/edit posts
- **Authorization Checks**: Users can only modify their own posts
- **Password Hashing**: Django's built-in password security
- **SQL Injection Prevention**: Django ORM protection

## 🎨 Customization

### Styling
- Bootstrap 5 is loaded via CDN
- Custom CSS is in `base.html` `<style>` tag
- Modify colors, fonts, and layout as needed

### Templates
- All templates extend `base.html`
- Easy to maintain consistent design
- Bootstrap classes for responsive design

### Models
Add fields to `BlogPost` in `models.py`:
```python
class BlogPost(models.Model):
    # ... existing fields ...
    featured_image = models.ImageField(upload_to='posts/', blank=True)
    tags = models.CharField(max_length=200, blank=True)
```

Remember to run migrations after model changes:
```bash
python manage.py makemigrations
python manage.py migrate
```

## 🐛 Troubleshooting

### Common Issues

**Issue**: `ModuleNotFoundError: No module named 'django'`
- **Solution**: Install Django: `pip install django`

**Issue**: Templates not found
- **Solution**: Ensure `blog_app/templates/blog_app/` directory exists and contains all HTML files

**Issue**: Static files not loading
- **Solution**: Run `python manage.py collectstatic` for production

**Issue**: Database locked error
- **Solution**: Close any other connections to db.sqlite3

## 📝 Development

### Running Tests
```bash
python manage.py test blog_app
```

### Creating Migrations
```bash
python manage.py makemigrations
```

### Applying Migrations
```bash
python manage.py migrate
```



## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👤 Author

Your Name
- GitHub: [@andriafraderick](https://github.com/andriafraderick/Blog)
- Email: andriafraderick02@com

## 🙏 Acknowledgments

- Django Framework
- Bootstrap Team
- Django Community


---

**Happy Blogging! 🎉**
