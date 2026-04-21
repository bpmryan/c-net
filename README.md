# c-net
Lab 3 &amp; 4 from sd.profbobby.com
Objectives

By completing this assignment, you will:

    Create your first ASP.NET Core Web API from scratch
    Understand the WebAPI project structure
    Build RESTful API endpoints with proper HTTP methods
    Implement a service layer for business logic
    Use dependency injection in ASP.NET Core
    Test your API with Swagger and Thunder Client
    Compare with your previous Express.js experience

Prerequisites

Before starting this assignment:

    ✅ Understand HTTP methods (GET, POST, PUT, DELETE)
    ✅ Have .NET 8 SDK installed
    ✅ Have Thunder Client extension in VS Code

Assignment: Book Library API

You will build a Book Library Management API that allows users to:

    Get all books or a single book by ID
    Add new books
    Update existing books
    Delete books
    Search books by title or author

This is similar in concept to the Task Management API (HW3), but implemented in C# with ASP.NET Core.
Project Setup
Step 1: Create the Project

# Navigate to your homework folder
cd ~/homework  # or wherever you keep homework

# Create a new Web API project
dotnet new webapi -n BookLibraryAPI
cd BookLibraryAPI
//if this doesn't work, you likely dont' have .net installed. See above.

Step 2: Examine the Generated Files

ASP.NET Core generates several files:

BookLibraryAPI/
├── Controllers/           # API controllers (your endpoints)
├── Properties/
│   └── launchSettings.json  # Development settings
├── appsettings.json      # Configuration
├── Program.cs            # Application entry point
└── BookLibraryAPI.csproj # Project file

Step 3: Clean Up Template Files

The template includes a sample WeatherForecastController.cs - delete it:

rm Controllers/WeatherForecastController.cs
rm WeatherForecast.cs  # If it exists

Part 1: Create the Book Model 
Instructions

Create a new file Models/Book.cs:

mkdir Models

Create Models/Book.cs:

namespace BookLibraryAPI.Models;

public class Book
{
    public int Id { get; set; }
    public string Title { get; set; } = string.Empty;
    public string Author { get; set; } = string.Empty;
    public string ISBN { get; set; } = string.Empty;
    public int PublishedYear { get; set; }
    public string Genre { get; set; } = string.Empty;
    public bool IsAvailable { get; set; } = true;
}

Key Concepts

    Model: Represents the data structure
    Properties: Auto-implemented properties with { get; set; }
    Default values: = string.Empty prevents null reference warnings
    Namespace: Organizes code (similar to modules in JavaScript)

Part 2: Create the Service Layer 

The service layer contains your business logic. This follows the Controller → Service → Data pattern.
Create the Service Interface

Create Services/IBookService.cs:

mkdir Services

using BookLibraryAPI.Models;

namespace BookLibraryAPI.Services;

public interface IBookService
{
    List<Book> GetAllBooks();
    Book? GetBookById(int id);
    List<Book> SearchBooks(string? title, string? author);
    Book CreateBook(Book book);
    Book? UpdateBook(int id, Book book);
    bool DeleteBook(int id);
}

Create the Service Implementation

Create Services/BookService.cs:

using BookLibraryAPI.Models;

namespace BookLibraryAPI.Services;

public class BookService : IBookService
{
    // In-memory storage (for now, before databases)
    private readonly List<Book> _books = new();
    private int _nextId = 1;

    public BookService()
    {
        // Seed with sample data
        _books.AddRange(new List<Book>
        {
            new Book
            {
                Id = _nextId++,
                Title = "The Pragmatic Programmer",
                Author = "Andrew Hunt and David Thomas",
                ISBN = "978-0201616224",
                PublishedYear = 1999,
                Genre = "Programming",
                IsAvailable = true
            },
            new Book
            {
                Id = _nextId++,
                Title = "Clean Code",
                Author = "Robert C. Martin",
                ISBN = "978-0132350884",
                PublishedYear = 2008,
                Genre = "Programming",
                IsAvailable = true
            },
            new Book
            {
                Id = _nextId++,
                Title = "Design Patterns",
                Author = "Gang of Four",
                ISBN = "978-0201633610",
                PublishedYear = 1994,
                Genre = "Programming",
                IsAvailable = false
            }
        });
    }

    public List<Book> GetAllBooks()
    {
        return _books;
    }

    public Book? GetBookById(int id)
    {
        return _books.FirstOrDefault(b => b.Id == id);
    }

    public List<Book> SearchBooks(string? title, string? author)
    {
        var query = _books.AsEnumerable();

        if (!string.IsNullOrEmpty(title))
        {
            query = query.Where(b => b.Title.Contains(title, StringComparison.OrdinalIgnoreCase));
        }

        if (!string.IsNullOrEmpty(author))
        {
            query = query.Where(b => b.Author.Contains(author, StringComparison.OrdinalIgnoreCase));
        }

        return query.ToList();
    }

    public Book CreateBook(Book book)
    {
        book.Id = _nextId++;
        _books.Add(book);
        return book;
    }

    public Book? UpdateBook(int id, Book book)
    {
        var existing = _books.FirstOrDefault(b => b.Id == id);
        if (existing == null)
        {
            return null;
        }

        // Update properties
        existing.Title = book.Title;
        existing.Author = book.Author;
        existing.ISBN = book.ISBN;
        existing.PublishedYear = book.PublishedYear;
        existing.Genre = book.Genre;
        existing.IsAvailable = book.IsAvailable;

        return existing;
    }

    public bool DeleteBook(int id)
    {
        var book = _books.FirstOrDefault(b => b.Id == id);
        if (book == null)
        {
            return false;
        }

        _books.Remove(book);
        return true;
    }
}

Key Concepts

    Interface: Contract defining what methods the service must implement
    Dependency Injection: We'll inject this service into controllers
    LINQ: Used for querying (FirstOrDefault, Where, Contains)
    Nullable return: Book? means method can return null
    Case-insensitive search: StringComparison.OrdinalIgnoreCase

Part 3: Register the Service

Before we can use the service, we must register it with the dependency injection container.
Edit Program.cs

Find the line that says:

var builder = WebApplication.CreateBuilder(args);

After the line:

builder.Services.AddControllers();

Add:

// Register our BookService
builder.Services.AddSingleton<IBookService, BookService>();

Your Program.cs should look like this:

var builder = WebApplication.CreateBuilder(args);

// Add services to the container.
builder.Services.AddControllers();
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();

// Register our BookService
builder.Services.AddSingleton<IBookService, BookService>();

var app = builder.Build();

// Configure the HTTP request pipeline.
if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();

Key Concepts

    Dependency Injection: ASP.NET Core manages object creation
    Singleton: One instance shared across all requests (OK for in-memory storage)
    Later we'll use Scoped: One instance per request (for database connections)

Part 4: Create the Books Controller 

Create Controllers/BooksController.cs:

using Microsoft.AspNetCore.Mvc;
using BookLibraryAPI.Models;
using BookLibraryAPI.Services;

namespace BookLibraryAPI.Controllers;

[ApiController]
[Route("api/[controller]")]
public class BooksController : ControllerBase
{
    private readonly IBookService _bookService;

    // Constructor injection
    public BooksController(IBookService bookService)
    {
        _bookService = bookService;
    }

    // GET: api/books
    [HttpGet]
    public ActionResult<List<Book>> GetAllBooks()
    {
        var books = _bookService.GetAllBooks();
        return Ok(books);
    }

    // GET: api/books/5
    [HttpGet("{id}")]
    public ActionResult<Book> GetBookById(int id)
    {
        var book = _bookService.GetBookById(id);

        if (book == null)
        {
            return NotFound(new { message = $"Book with ID {id} not found" });
        }

        return Ok(book);
    }

    // GET: api/books/search?title=clean&author=martin
    [HttpGet("search")]
    public ActionResult<List<Book>> SearchBooks([FromQuery] string? title, [FromQuery] string? author)
    {
        if (string.IsNullOrEmpty(title) && string.IsNullOrEmpty(author))
        {
            return BadRequest(new { message = "Please provide at least one search parameter (title or author)" });
        }

        var books = _bookService.SearchBooks(title, author);
        return Ok(new
        {
            count = books.Count,
            results = books
        });
    }

    // POST: api/books
    [HttpPost]
    public ActionResult<Book> CreateBook([FromBody] Book book)
    {
        // Validation
        if (string.IsNullOrEmpty(book.Title))
        {
            return BadRequest(new { message = "Title is required" });
        }

        if (string.IsNullOrEmpty(book.Author))
        {
            return BadRequest(new { message = "Author is required" });
        }

        var createdBook = _bookService.CreateBook(book);

        // Return 201 Created with location header
        return CreatedAtAction(
            nameof(GetBookById),
            new { id = createdBook.Id },
            createdBook
        );
    }

    // PUT: api/books/5
    [HttpPut("{id}")]
    public ActionResult<Book> UpdateBook(int id, [FromBody] Book book)
    {
        // Validation
        if (string.IsNullOrEmpty(book.Title))
        {
            return BadRequest(new { message = "Title is required" });
        }

        if (string.IsNullOrEmpty(book.Author))
        {
            return BadRequest(new { message = "Author is required" });
        }

        var updatedBook = _bookService.UpdateBook(id, book);

        if (updatedBook == null)
        {
            return NotFound(new { message = $"Book with ID {id} not found" });
        }

        return Ok(updatedBook);
    }

    // DELETE: api/books/5
    [HttpDelete("{id}")]
    public ActionResult DeleteBook(int id)
    {
        bool deleted = _bookService.DeleteBook(id);

        if (!deleted)
        {
            return NotFound(new { message = $"Book with ID {id} not found" });
        }

        return NoContent();  // 204 No Content
    }

    // GET: api/books/stats
    [HttpGet("stats")]
    public ActionResult GetStatistics()
    {
        var allBooks = _bookService.GetAllBooks();

        return Ok(new
        {
            totalBooks = allBooks.Count,
            availableBooks = allBooks.Count(b => b.IsAvailable),
            checkedOutBooks = allBooks.Count(b => !b.IsAvailable),
            genres = allBooks.Select(b => b.Genre).Distinct().OrderBy(g => g).ToList()
        });
    }
}

Key Concepts

    [ApiController]: Enables automatic model validation and binding
    [Route]: Defines the base URL (/api/books)
    [HttpGet], [HttpPost], etc.: Maps HTTP methods to actions
    Route parameters: {id} captures URL segments
    Query parameters: [FromQuery] binds query string values
    Request body: [FromBody] binds JSON from request body
    ActionResult: Return type for API actions
    Status codes: Ok() (200), Created() (201), BadRequest() (400), NotFound() (404), NoContent() (204)
    CreatedAtAction: Returns 201 with Location header

Part 5: Run and Test 
Run the API

dotnet run

You should see output like:

info: Microsoft.Hosting.Lifetime[14]
      Now listening on: https://localhost:7001
      Now listening on: http://localhost:5001

Test with Swagger

    Open your browser to: https://localhost:7001/swagger
    You'll see the Swagger UI with all your endpoints
    Click "Try it out" on any endpoint to test it

Test with Thunder Client

Create a new Thunder Client collection called "HW5 - Book Library API".
Test 1: GET All Books

    Method: GET
    URL: https://localhost:7001/api/books
    Expected: 200 OK, array of 3 books

Test 2: GET Single Book

    Method: GET
    URL: https://localhost:7001/api/books/1
    Expected: 200 OK, "The Pragmatic Programmer" book

Test 3: GET Non-existent Book

    Method: GET
    URL: https://localhost:7001/api/books/999
    Expected: 404 Not Found

Test 4: Search by Title

    Method: GET
    URL: https://localhost:7001/api/books/search?title=clean
    Expected: 200 OK, "Clean Code" book

Test 5: Search by Author

    Method: GET
    URL: https://localhost:7001/api/books/search?author=martin
    Expected: 200 OK, "Clean Code" book

Test 6: POST Create Book

    Method: POST
    URL: https://localhost:7001/api/books
    Headers: Content-Type: application/json
    Body:

    {
      "title": "Refactoring",
      "author": "Martin Fowler",
      "isbn": "978-0134757599",
      "publishedYear": 2018,
      "genre": "Programming",
      "isAvailable": true
    }

    Expected: 201 Created with Location header

Test 7: POST Invalid Book (Missing Title)

    Method: POST
    URL: https://localhost:7001/api/books
    Body:

    {
      "author": "John Doe",
      "isbn": "123",
      "publishedYear": 2020,
      "genre": "Fiction"
    }

    Expected: 400 Bad Request

Test 8: PUT Update Book

    Method: PUT
    URL: https://localhost:7001/api/books/1
    Body:

    {
      "title": "The Pragmatic Programmer (20th Anniversary Edition)",
      "author": "Andrew Hunt and David Thomas",
      "isbn": "978-0135957059",
      "publishedYear": 2019,
      "genre": "Programming",
      "isAvailable": true
    }

    Expected: 200 OK with updated book

Test 9: DELETE Book

    Method: DELETE
    URL: https://localhost:7001/api/books/3
    Expected: 204 No Content

Test 10: GET Statistics

    Method: GET
    URL: https://localhost:7001/api/books/stats
    Expected: 200 OK with statistics object

Part 6: Fix SQL Injection Vulnerability 
What to Submit

Show me your swagger console and demo the full functionality of Swagger. Then show me the SQL attack payload and the parameterized handle

API Endpoints
Method 	Endpoint 	Description
GET 	/api/books 	Get all books
GET 	/api/books/{id} 	Get book by ID
GET 	/api/books/search 	Search books (query params: title, author)
POST 	/api/books 	Create new book
PUT 	/api/books/{id} 	Update book
DELETE 	/api/books/{id} 	Delete book
GET 	/api/books/stats 	Get library statistics
Project Structure

BookLibraryAPI/
├── Controllers/
│   └── BooksController.cs      # API endpoints
├── Models/
│   └── Book.cs                  # Book model
├── Services/
│   ├── IBookService.cs          # Service interface
│   └── BookService.cs           # Service implementation
└── Program.cs                   # App configuration & DI

Technologies Used

    ASP.NET Core 8.0 Web API
    C# 12
    Dependency Injection
    Swagger/OpenAPI
    LINQ
