# LAB 04 | CREATE CONTROLLERS AND IMPLEMENT API ENDPOINTS

### What is an API?

API stands for Application Programming Interface.

It acts as a communication bridge between two applications.

Example:

A frontend application sends a request:

```http
GET /api/students
```

The ASP.NET Core API processes the request and returns student information in JSON format.

---

##  What is a Controller?

A Controller is a C# class responsible for handling incoming HTTP requests and returning appropriate responses.

In ASP.NET Core Web API, controllers contain action methods that handle requests such as GET, POST, PUT and DELETE.

Example:

```csharp
[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok("All Students");
    }
}
```

### Important Attributes

| Attribute | Purpose |
|---|---|
| `[ApiController]` | Enables API-specific behavior. |
| `[Route]` | Defines the URL pattern. |
| `[HttpGet]` | Handles GET requests. |
| `[HttpPost]` | Handles POST requests. |
| `[HttpPut]` | Handles PUT requests. |
| `[HttpDelete]` | Handles DELETE requests. |

### What is ControllerBase?

`ControllerBase` is a base class that provides methods and functionality required to build Web APIs.

It provides methods such as:

- `Ok()` – Returns HTTP 200.
- `NotFound()` – Returns HTTP 404.
- `BadRequest()` – Returns HTTP 400.
- `CreatedAtAction()` – Returns HTTP 201.
- `NoContent()` – Returns HTTP 204.

---

##  What is an Action Method?

An action method is a public method inside a controller that handles a particular HTTP request.

Example:

```csharp
[HttpGet]
public IActionResult GetAll()
{
    return Ok("Student List");
}
```

Here:
- `[HttpGet]` specifies the HTTP method.
- `GetAll()` is the action method.
- `Ok()` returns a successful HTTP response.

---

##  What is Routing?

Routing determines which controller and action method should handle an incoming request.

Example:

```csharp
[Route("api/[controller]")]
```

If the controller name is `StudentsController`, the route becomes:

```text
/api/students
```

The word `Controller` is automatically removed.

### Route Parameter

A route parameter allows us to pass values through the URL.

Example:

```csharp
[HttpGet("{id}")]
public IActionResult GetById(int id)
{
    return Ok(id);
}
```

Request:

```http
GET /api/students/101
```

Here, `101` is passed to the `id` parameter.

---

##  What is IActionResult?

`IActionResult` is an interface used as a return type for controller action methods.

It allows an action method to return different HTTP responses.

Example:

```csharp
public IActionResult GetStudent()
{
    return Ok("Student Found");
}
```

---

##  What is In-Memory Data?

In-memory data means information stored temporarily in the application's memory instead of a database.

For this practical, we will use:

```csharp
static List<Student> students = new List<Student>();
```

The list will contain five preloaded student records.

**Important:** In-memory data is temporary. It is lost when the application restarts. It is used here because the lab specifically requires it, not as a replacement for SQL Server in a real application.

---

##  Create ASP.NET Core Web API Project

Open the terminal and execute:

```bash
dotnet new webapi -n CourseHub
```

Navigate to the project:

```bash
cd CourseHub
```

Open the project:

```bash
code .
```

##  Install Required NuGet Packages

Execute the following commands in the terminal to install the required packages.

**1. Microsoft.AspNetCore.OpenApi**

```bash
dotnet add package Microsoft.AspNetCore.OpenApi
```

**2. Swashbuckle.AspNetCore**

```bash
dotnet add package Swashbuckle.AspNetCore
```

These packages are used for API documentation and Swagger UI integration.

---

##  Create Project Structure

Create the following folders and files:

```text
CourseHub
│
├── Controllers
│   └── StudentsController.cs
│
├── Models
│   ├── Student.cs
│   └── Subject.cs
│
├── Data
│   └── StudentData.cs
│
├── Program.cs
│
└── CourseHub.csproj
```

##  Create Subject Class

File: `Models/Subject.cs`

```csharp
namespace CourseHub.Models;

public class Subject
{
    public int SubjectId { get; set; }

    public string SubjectName { get; set; }
}
```

##  Create Student Class

File: `Models/Student.cs`

```csharp
using System.Collections.Generic;

namespace CourseHub.Models;

public class Student
{
    public int StudentId { get; set; }

    public string FullName { get; set; }

    public List<Subject> Subjects { get; set; }
}
```

## Create Static In-Memory Student Data

File: `Data/StudentData.cs`

```csharp
using System.Collections.Generic;
using CourseHub.Models;

namespace CourseHub.Data;

public static class StudentData
{
    public static List<Student> Students = new List<Student>
    {
        new Student
        {
            StudentId = 1,
            FullName = "Rahul Patel",
            Subjects = new List<Subject>
            {
                new Subject { SubjectId = 1, SubjectName = "C#" },
                new Subject { SubjectId = 2, SubjectName = "Database" }
            }
        },

        new Student
        {
            StudentId = 2,
            FullName = "Priya Shah",
            Subjects = new List<Subject>
            {
                new Subject { SubjectId = 3, SubjectName = "Java" },
                new Subject { SubjectId = 4, SubjectName = "Python" }
            }
        },

        new Student
        {
            StudentId = 3,
            FullName = "Amit Mehta",
            Subjects = new List<Subject>
            {
                new Subject { SubjectId = 5, SubjectName = "HTML" },
                new Subject { SubjectId = 6, SubjectName = "CSS" }
            }
        },

        new Student
        {
            StudentId = 4,
            FullName = "Neha Desai",
            Subjects = new List<Subject>
            {
                new Subject { SubjectId = 7, SubjectName = "ASP.NET Core" },
                new Subject { SubjectId = 8, SubjectName = "SQL Server" }
            }
        },

        new Student
        {
            StudentId = 5,
            FullName = "Karan Joshi",
            Subjects = new List<Subject>
            {
                new Subject { SubjectId = 9, SubjectName = "JavaScript" },
                new Subject { SubjectId = 10, SubjectName = "React" }
            }
        }
    };
}
```

##  Create StudentsController

File: `Controllers/StudentsController.cs`

```csharp
using Microsoft.AspNetCore.Mvc;
using CourseHub.Data;
using CourseHub.Models;

namespace CourseHub.Controllers;

[ApiController]
[Route("api/[controller]")]
public class StudentsController : ControllerBase
{
    // GET: api/students
    [HttpGet]
    public IActionResult GetAll()
    {
        return Ok(StudentData.Students);
    }

    // GET: api/students/1
    [HttpGet("{id}")]
    public IActionResult GetById(int id)
    {
        Student student = StudentData.Students
            .FirstOrDefault(s => s.StudentId == id);

        if (student == null)
        {
            return NotFound("Student Not Found");
        }

        return Ok(student);
    }

    // GET: api/students/1/subjects
    [HttpGet("{id}/subjects")]
    public IActionResult GetSubjects(int id)
    {
        Student student = StudentData.Students
            .FirstOrDefault(s => s.StudentId == id);

        if (student == null)
        {
            return NotFound("Student Not Found");
        }

        return Ok(student.Subjects);
    }
}
```

##  Configure Program.cs

File: `Program.cs`

```csharp
var builder = WebApplication.CreateBuilder(args);

builder.Services.AddControllers();

builder.Services.AddEndpointsApiExplorer();

builder.Services.AddSwaggerGen();

var app = builder.Build();

if (app.Environment.IsDevelopment())
{
    app.UseSwagger();
    app.UseSwaggerUI();
}

app.UseHttpsRedirection();

app.UseAuthorization();

app.MapControllers();

app.Run();
```

# API ENDPOINTS AND TESTING

Run the application:

```bash
dotnet run
```

Use Swagger or Postman to test the following endpoints.

| Method | Endpoint | Description |
|---|---|---|
| GET | `/api/students` | Fetch all students |
| GET | `/api/students/1` | Fetch student by ID |
| GET | `/api/students/1/subjects` | Fetch subjects of student |
