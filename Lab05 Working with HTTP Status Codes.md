# LAB 05 | IMPLEMENT HTTP STATUS CODES IN STUDENT AND SUBJECT MANAGEMENT WEB API

### What are HTTP Status Codes?

HTTP status codes are three-digit numbers returned by the server after receiving a request from a client.

They tell the client whether the request was successful or whether an error occurred.

**Example:**

When a client requests all students:

```http
GET /api/students
```

If the request is successful, the API returns:

```http
200 OK
```

This means the request was completed successfully.

### Categories of HTTP Status Codes

HTTP status codes are divided into five categories.

| Category | Range | Meaning |
|---|---|---|
| 1xx | 100–199 | Informational responses |
| 2xx | 200–299 | Successful responses |
| 3xx | 300–399 | Redirection responses |
| 4xx | 400–499 | Client error responses |
| 5xx | 500–599 | Server error responses |

### A. 1xx – Informational Responses

These status codes indicate that the server has received the request and communication is continuing.

| Status Code | Name | Meaning |
|---|---|---|
| 100 | Continue | Client can continue sending the request. |
| 101 | Switching Protocols | Server agrees to switch communication protocols. |
| 102 | Processing | Server has received the request and is still processing it. |
| 103 | Early Hints | Server sends early information before the final response. |

**Note:** These responses are generally handled by servers and HTTP infrastructure rather than normal API action methods.

### B. 2xx – Success Responses

These status codes indicate that the request was received and processed successfully.

| Status Code | Name | Meaning |
|---|---|---|
| 200 | OK | Request completed successfully. |
| 201 | Created | A new resource was successfully created. |
| 202 | Accepted | Request accepted for processing, but processing is not completed yet. |
| 204 | No Content | Request successful, but no response body is returned. |
| 205 | Reset Content | Client should reset the current form or view. |
| 206 | Partial Content | Server returns only the requested part of a resource. |

### C. 3xx – Redirection Responses

These status codes indicate that the client needs to take another action, usually by accessing a different URL.

| Status Code | Name | Meaning |
|---|---|---|
| 301 | Moved Permanently | Resource has permanently moved to another URL. |
| 302 | Found | Resource is temporarily available at another URL. |
| 303 | See Other | Client should access another URL using GET. |
| 304 | Not Modified | Resource has not changed since the last request. |
| 307 | Temporary Redirect | Temporary redirection without changing the request method. |
| 308 | Permanent Redirect | Permanent redirection without changing the request method. |

### D. 4xx – Client Error Responses

These status codes indicate that the request cannot be completed because of a problem with the client request or requested resource.

| Status Code | Name | Meaning |
|---|---|---|
| 400 | Bad Request | Request contains invalid data. |
| 401 | Unauthorized | Authentication is required or login details are invalid. |
| 403 | Forbidden | User does not have permission to access the resource. |
| 404 | Not Found | Requested resource does not exist. |
| 405 | Method Not Allowed | HTTP method is not supported for the requested endpoint. |
| 409 | Conflict | Request conflicts with the current state of the resource. |

### E. 5xx – Server Error Responses

These status codes indicate that the server failed to complete a valid request because of a server-side problem.

| Status Code | Name | Meaning |
|---|---|---|
| 500 | Internal Server Error | Unexpected error occurred on the server. |
| 501 | Not Implemented | Server does not support the requested functionality. |
| 502 | Bad Gateway | Server received an invalid response from another server. |
| 503 | Service Unavailable | Server is temporarily unable to handle requests. |
| 504 | Gateway Timeout | Server did not receive a timely response from another server. |
| 505 | HTTP Version Not Supported | Server does not support the HTTP version used in the request. |

### Common ASP.NET Core Response Methods

In ASP.NET Core Web API, `ControllerBase` provides methods that help us return HTTP status codes from action methods.

| Method | HTTP Status Code | Meaning |
|---|---|---|
| `Ok()` | 200 | Request successful. |
| `CreatedAtAction()` | 201 | New resource created. |
| `Accepted()` | 202 | Request accepted for processing. |
| `NoContent()` | 204 | Successful request without response body. |
| `BadRequest()` | 400 | Invalid request. |
| `NotFound()` | 404 | Resource not found. |
| `Conflict()` | 409 | Request conflicts with the current resource state. |
| `StatusCode(500)` | 500 | Internal server error. |

**Syntax:**

```csharp
return Ok();
return BadRequest();
return NotFound();
return Conflict();
return NoContent();
return StatusCode(500);
```

We can also send a message with a status code:

```csharp
return BadRequest("Invalid student details.");
```

## 4. Explain with Examples

### Example 1: Using 200 OK

This status code is returned when the requested operation is completed successfully.

**Action Method:**

```csharp
[HttpGet]
public IActionResult GetAllStudents()
{
    return Ok(StudentData.Students);
}
```

**Explanation:**

- `[HttpGet]` handles the GET request.
- `GetAllStudents()` retrieves all student records.
- `Ok()` returns the student list with HTTP status code 200.
- The response contains the student data.

**Example Request:**

```http
GET /api/students
```

**Expected Response:**

```http
200 OK
```

### Example 2: Using 201 Created

This status code is returned when a new resource is successfully created.

**Action Method:**

```csharp
[HttpPost]
public IActionResult AddStudent(Student student)
{
    student.Id = StudentData.Students.Count + 1;

    StudentData.Students.Add(student);

    return CreatedAtAction(
        nameof(GetStudentById),
        new { id = student.Id },
        student
    );
}
```

**Explanation:**

- `[HttpPost]` handles the POST request.
- `AddStudent()` receives student details.
- A new ID is assigned to the student.
- The student is added to the existing student list.
- `CreatedAtAction()` returns HTTP status code 201 along with the created student details and the URL to retrieve the student.

**Expected Response:**

```http
201 Created
```

### Example 3: Using 400 Bad Request

This status code is returned when the client sends invalid data.

**Action Method:**

```csharp
[HttpPost("validate")]
public IActionResult ValidateStudent(Student student)
{
    if (string.IsNullOrEmpty(student.Name))
    {
        return BadRequest("Student name is required.");
    }

    if (student.Age <= 0)
    {
        return BadRequest("Invalid student age.");
    }

    return Ok("Student details are valid.");
}
```

**Explanation:**

- The method receives student details.
- It checks whether the student name is empty.
- It checks whether the student age is valid.
- If any condition fails, `BadRequest()` returns status code 400.
- If all details are valid, `Ok()` returns status code 200.

**Expected Response:**

```http
400 Bad Request
```

### Example 4: Using 404 Not Found

This status code is returned when the requested student or subject does not exist.

**Action Method:**

```csharp
[HttpGet("{id}")]
public IActionResult GetStudentById(int id)
{
    var student = StudentData.Students
        .FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found.");
    }

    return Ok(student);
}
```

**Explanation:**

- The method receives a student ID.
- `FirstOrDefault()` searches for the student.
- If the student does not exist, `NotFound()` returns status code 404.
- Otherwise, `Ok()` returns the student details.

**Expected Response:**

```http
404 Not Found
```

### Example 5: Using 204 No Content

This status code is returned when an operation is successful but there is no response body.

**Action Method:**

```csharp
[HttpDelete("{id}")]
public IActionResult DeleteStudent(int id)
{
    var student = StudentData.Students
        .FirstOrDefault(s => s.Id == id);

    if (student == null)
    {
        return NotFound("Student not found.");
    }

    StudentData.Students.Remove(student);

    return NoContent();
}
```

**Explanation:**

- `[HttpDelete("{id}")]` handles the DELETE request.
- The method searches for the student using the given ID.
- If the student does not exist, it returns 404 Not Found.
- If the student exists, it is removed from the list.
- `NoContent()` returns status code 204 without a response body.

**Expected Response:**

```http
204 No Content
```

### Example 6: Using 409 Conflict

This status code is returned when the requested operation conflicts with existing data.

**Action Method:**

```csharp
[HttpPost("add")]
public IActionResult AddStudent(Student student)
{
    bool exists = StudentData.Students
        .Any(s => s.Email == student.Email);

    if (exists)
    {
        return Conflict("Student email already exists.");
    }

    student.Id = StudentData.Students.Count + 1;

    StudentData.Students.Add(student);

    return Ok("Student added successfully.");
}
```

**Explanation:**

- The method receives student details.
- `Any()` checks whether the email already exists.
- If the email is already registered, `Conflict()` returns status code 409.
- Otherwise, the new student is added to the list.

**Expected Response:**

```http
409 Conflict
```

**Note:** The examples use the existing in-memory student collection. The email property should be available in the `Student` model for Example 6.

## 5. Project Folder Structure

We will continue using the existing Lab 4 project. No new project or model classes are required.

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

### Changes in Lab 5

- Update `StudentsController.cs` to return appropriate HTTP status codes.
- Implement success responses using `Ok()`, `CreatedAtAction()` and `NoContent()`.
- Implement error responses using `BadRequest()`, `NotFound()` and `Conflict()`.
- Keep the existing `Student.cs` and `Subject.cs` model classes.
- Keep the existing in-memory student data.
- No additional changes are required in `Program.cs` for basic status code responses.
