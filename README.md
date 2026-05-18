# LMS_GitHub_Copilot

<img width="4000" height="3000" alt="collage" src="https://github.com/user-attachments/assets/243c2e56-13ab-4a26-99ef-53b029ff6dc9" />


# 📚 Library Management System

A professional, full-stack Library Management System built with **Django** and **Django REST Framework** (DRF). Features a complete CRUD API with a modern, responsive HTML/CSS/JavaScript interface.

## 🚀 Features

### Backend (Django + DRF)
- ✅ **Complete REST API** with all HTTP methods (GET, POST, PUT, PATCH, DELETE)
- ✅ **Book Model** with comprehensive fields (title, author, ISBN, genre, etc.)
- ✅ **Search & Filter** - Search by title, author, ISBN; filter by genre and status
- ✅ **Custom Actions** - Mark books as issued/available, get statistics
- ✅ **Admin Interface** - Full Django admin for managing books
- ✅ **CORS Support** - Cross-Origin Resource Sharing enabled
- ✅ **Pagination** - Built-in pagination support

### Frontend (HTML/CSS/JavaScript)
- 🎨 **Modern UI** - Professional gradient design with smooth animations
- 📱 **Responsive Design** - Works on desktop, tablet, and mobile
- 🔍 **Search & Filter** - Real-time search and genre filtering
- ➕ **Add Books** - Form to add new books
- ✏️ **Edit Books** - Update existing book information
- 🗑️ **Delete Books** - Remove books from library
- 📊 **Statistics** - Display total, available, and issued books
- 🔄 **Real-time Updates** - Auto-refresh data every 10 seconds

## 📦 Installation & Setup

### Prerequisites
- Python 3.8+
- Virtual Environment (recommended)

### 1. Navigate to Project Directory
```bash
cd "d:\RachanaVM-033 GENERATIVE AI AND PROMPT ENGINEERING\API_GC"
```

### 2. Activate Virtual Environment
```bash
# Windows
.\ds\Scripts\activate

# Linux/Mac
source ds/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Migrations
```bash
python manage.py migrate
```

### 5. Create Superuser (if not already created)
```bash
python create_superuser.py
```
- **Username**: admin
- **Password**: admin123
- **Email**: admin@library.com

### 6. Add Sample Books (optional)
```bash
python add_sample_books.py
```

### 7. Start Development Server
```bash
python manage.py runserver
```

The application will be available at: `http://localhost:8000`

## 🌐 API Endpoints

### Books Endpoints
```
GET    /api/books/                      # List all books
POST   /api/books/                      # Create a new book
GET    /api/books/{id}/                 # Retrieve specific book
PUT    /api/books/{id}/                 # Update a book
PATCH  /api/books/{id}/                 # Partial update
DELETE /api/books/{id}/                 # Delete a book
```

### Custom Actions
```
GET    /api/books/by_genre/?genre=Fiction           # Filter by genre
GET    /api/books/by_status/?status=Available       # Filter by status
GET    /api/books/available/                        # Get all available books
POST   /api/books/{id}/mark_issued/                 # Mark book as issued
POST   /api/books/{id}/mark_available/              # Mark book as available
GET    /api/books/statistics/                       # Get library statistics
```

### Admin
```
GET/POST /admin/                        # Django Admin Interface
```

## 🎯 Usage

### Web Interface
1. Visit `http://localhost:8000`
2. Click **"Go to Dashboard"** to access the main interface
3. View all books in the table
4. **Add Book** - Fill the form on the left and click "Add Book"
5. **Search** - Use the search bar to find books
6. **Filter** - Filter books by genre
7. **Edit** - Click "Edit" button to modify a book
8. **Issue/Return** - Click "Issue" to mark as issued or "Return" to mark as available
9. **Delete** - Click "Delete" to remove a book
10. View real-time statistics at the top

### API Testing with cURL

**Get All Books:**
```bash
curl http://localhost:8000/api/books/
```

**Create a Book:**
```bash
curl -X POST http://localhost:8000/api/books/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "New Book",
    "author": "Author Name",
    "isbn": "978-1234567890",
    "genre": "Fiction",
    "publisher": "Publisher",
    "publication_date": "2024-01-01",
    "pages": 300,
    "quantity": 5,
    "description": "A great book",
    "status": "Available"
  }'
```

**Update a Book:**
```bash
curl -X PUT http://localhost:8000/api/books/1/ \
  -H "Content-Type: application/json" \
  -d '{
    "title": "Updated Title",
    "author": "Updated Author",
    "isbn": "978-1234567890",
    "genre": "Fiction",
    "publisher": "Publisher",
    "publication_date": "2024-01-01",
    "pages": 300,
    "quantity": 5,
    "status": "Available"
  }'
```

**Delete a Book:**
```bash
curl -X DELETE http://localhost:8000/api/books/1/
```

**Mark Book as Issued:**
```bash
curl -X POST http://localhost:8000/api/books/1/mark_issued/
```

**Mark Book as Available:**
```bash
curl -X POST http://localhost:8000/api/books/1/mark_available/
```

**Get Statistics:**
```bash
curl http://localhost:8000/api/books/statistics/
```

## 📁 Project Structure

```
API_GC/
├── manage.py                    # Django management script
├── create_superuser.py          # Script to create admin user
├── add_sample_books.py          # Script to add sample books
├── db.sqlite3                   # SQLite database
├── library_project/             # Main Django project
│   ├── settings.py              # Project settings
│   ├── urls.py                  # Main URL configuration
│   ├── asgi.py                  # ASGI config
│   └── wsgi.py                  # WSGI config
├── books/                       # Books app
│   ├── models.py                # Book model
│   ├── serializers.py           # DRF serializers
│   ├── views.py                 # ViewSets
│   ├── urls.py                  # App URLs
│   ├── admin.py                 # Admin configuration
│   └── migrations/              # Database migrations
├── templates/                   # HTML templates
│   ├── index.html               # Home page
│   └── dashboard.html           # Dashboard/Main interface
└── ds/                          # Virtual environment
```

## 📋 Book Model Fields

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `id` | Integer | Auto | Primary key |
| `title` | String | Yes | Book title (max 255 chars, indexed) |
| `author` | String | Yes | Author name |
| `isbn` | String | Yes | ISBN (unique, max 20 chars) |
| `genre` | Choice | Yes | Fiction, Non-Fiction, Science, History, etc. |
| `publisher` | String | Yes | Publisher name |
| `publication_date` | Date | Yes | Publication date |
| `pages` | Integer | Yes | Number of pages |
| `quantity` | Integer | Yes | Number of copies |
| `status` | Choice | Yes | Available, Issued, Damaged |
| `description` | Text | No | Book description |
| `created_at` | DateTime | Auto | Creation timestamp |
| `updated_at` | DateTime | Auto | Last update timestamp |

## 🎓 Genre Options

- Fiction
- Non-Fiction
- Science
- History
- Mystery
- Romance
- Technology
- Self-Help
- Biography
- Other

## 📊 Statistics Endpoint Response

```json
{
  "total_books": 10,
  "available": 8,
  "issued": 2,
  "genres": ["Fiction", "Non-Fiction", "Science", "Technology", "Biography", "Self-Help"],
  "total_copies": 10
}
```

## 🔐 Admin Access

- **URL**: `http://localhost:8000/admin/`
- **Username**: admin
- **Password**: admin123

## 🛠️ Development Notes

### Adding New Features

1. **Create a new field** in `books/models.py`
2. **Create migration**: `python manage.py makemigrations`
3. **Apply migration**: `python manage.py migrate`
4. **Update serializer** in `books/serializers.py`
5. **Update admin** in `books/admin.py`
6. **Update frontend** in `templates/dashboard.html`

### Troubleshooting

**Port already in use:**
```bash
python manage.py runserver 8001
```

**Database issues:**
```bash
python manage.py flush  # Clear all data
python manage.py migrate  # Recreate tables
```

**Virtual environment issues:**
```bash
python -m venv ds  # Recreate virtual environment
```

## 📱 API Response Examples

### List Books Response
```json
[
  {
    "id": 1,
    "title": "To Kill a Mockingbird",
    "author": "Harper Lee",
    "isbn": "978-0061120084",
    "genre": "Fiction",
    "quantity": 5,
    "status": "Available"
  }
]
```

### Book Detail Response
```json
{
  "id": 1,
  "title": "To Kill a Mockingbird",
  "author": "Harper Lee",
  "isbn": "978-0061120084",
  "genre": "Fiction",
  "publisher": "J. B. Lippincott & Co.",
  "publication_date": "1960-07-11",
  "pages": 281,
  "quantity": 5,
  "status": "Available",
  "description": "A classic of modern American literature...",
  "created_at": "2024-01-01T10:00:00Z",
  "updated_at": "2024-01-01T10:00:00Z"
}
```

## 🤝 Contributing

Feel free to fork and submit pull requests with improvements!

## 📄 License

MIT License - Feel free to use for personal or commercial projects.

## 📞 Support

For issues or questions, please refer to the code comments and docstrings or check the Django/DRF documentation.

---

**Happy Library Management! 📚✨**
