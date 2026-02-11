# Spring Boot Annotations Quick Reference

## Controller Annotations

### @RestController
- Combines @Controller and @ResponseBody
- Indicates that the class is a REST controller
- All methods return data directly (not views)
```java
@RestController
public class BookController { }
```

### @RequestMapping
- Maps HTTP requests to handler methods
- Can be used at class level to define base path
```java
@RequestMapping("/api/books")
public class BookController { }
```

## HTTP Method Annotations

### @GetMapping
- Handles HTTP GET requests
- Used for retrieving data
```java
@GetMapping
public List<Book> getAllBooks() { }

@GetMapping("/{id}")
public Book getBookById(@PathVariable Long id) { }
```

### @PostMapping
- Handles HTTP POST requests
- Used for creating new resources
```java
@PostMapping
public Book addBook(@RequestBody Book book) { }
```

### @PutMapping
- Handles HTTP PUT requests
- Used for updating entire resources
```java
@PutMapping("/{id}")
public Book updateBook(@PathVariable Long id, @RequestBody Book book) { }
```

### @PatchMapping
- Handles HTTP PATCH requests
- Used for partial updates
```java
@PatchMapping("/{id}/stock")
public Product updateStock(@PathVariable Long id, @RequestParam int quantity) { }
```

### @DeleteMapping
- Handles HTTP DELETE requests
- Used for deleting resources
```java
@DeleteMapping("/{id}")
public void deleteBook(@PathVariable Long id) { }
```

## Parameter Annotations

### @PathVariable
- Extracts values from URI path
- Used for dynamic URL segments
```java
@GetMapping("/books/{id}")
public Book getBook(@PathVariable Long id) { }

@GetMapping("/students/major/{major}")
public List<Student> getByMajor(@PathVariable String major) { }
```

### @RequestParam
- Extracts query parameters from URL
- Used for filtering and searching
```java
@GetMapping("/books/search")
public List<Book> search(@RequestParam String title) { }

@GetMapping("/students/filter")
public List<Student> filter(@RequestParam Double gpa) { }

// Optional parameter
@GetMapping("/products")
public List<Product> getAll(@RequestParam(required = false) Integer page) { }
```

### @RequestBody
- Maps HTTP request body to Java object
- Used in POST and PUT requests
```java
@PostMapping
public Book addBook(@RequestBody Book book) { }
```

## Response Handling

### ResponseEntity
- Represents entire HTTP response (status, headers, body)
- Provides fine-grained control over response
```java
// Return 200 OK with body
return ResponseEntity.ok(book);

// Return 201 Created with body
return ResponseEntity.status(HttpStatus.CREATED).body(book);

// Return 204 No Content
return ResponseEntity.noContent().build();

// Return 404 Not Found
return ResponseEntity.notFound().build();
```

## Common HTTP Status Codes

| Code | Status | Usage |
|------|--------|-------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST |
| 204 | No Content | Successful DELETE |
| 404 | Not Found | Resource not found |

## URL Patterns

### Path Variables
```
/api/books/{id}           → /api/books/1
/api/students/major/{major} → /api/students/major/Computer Science
```

### Query Parameters
```
/api/books/search?title=clean
/api/students/filter?gpa=3.5
/api/products?page=0&limit=5
/api/menu/available?available=true
```

## Complete Example

```java
@RestController
@RequestMapping("/api/books")
public class BookController {
    
    private List<Book> books = new ArrayList<>();
    
    // GET all books
    @GetMapping
    public ResponseEntity<List<Book>> getAllBooks() {
        return ResponseEntity.ok(books);
    }
    
    // GET book by ID
    @GetMapping("/{id}")
    public ResponseEntity<Book> getBookById(@PathVariable Long id) {
        return books.stream()
                .filter(book -> book.getId().equals(id))
                .findFirst()
                .map(ResponseEntity::ok)
                .orElse(ResponseEntity.notFound().build());
    }
    
    // GET with query parameter
    @GetMapping("/search")
    public ResponseEntity<List<Book>> searchBooks(@RequestParam String title) {
        List<Book> result = books.stream()
                .filter(book -> book.getTitle().contains(title))
                .toList();
        return ResponseEntity.ok(result);
    }
    
    // POST new book
    @PostMapping
    public ResponseEntity<Book> addBook(@RequestBody Book book) {
        books.add(book);
        return ResponseEntity.status(HttpStatus.CREATED).body(book);
    }
    
    // PUT update book
    @PutMapping("/{id}")
    public ResponseEntity<Book> updateBook(@PathVariable Long id, 
                                          @RequestBody Book updatedBook) {
        for (int i = 0; i < books.size(); i++) {
            if (books.get(i).getId().equals(id)) {
                books.set(i, updatedBook);
                return ResponseEntity.ok(updatedBook);
            }
        }
        return ResponseEntity.notFound().build();
    }
    
    // PATCH partial update
    @PatchMapping("/{id}/status")
    public ResponseEntity<Book> updateStatus(@PathVariable Long id, 
                                            @RequestParam String status) {
        // Update logic here
        return ResponseEntity.ok(book);
    }
    
    // DELETE book
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteBook(@PathVariable Long id) {
        boolean removed = books.removeIf(book -> book.getId().equals(id));
        return removed ? ResponseEntity.noContent().build() 
                      : ResponseEntity.notFound().build();
    }
}
```

## Tips

1. **Use @PathVariable** for resource identification (e.g., /books/{id})
2. **Use @RequestParam** for filtering and searching (e.g., /books?title=clean)
3. **Use @RequestBody** for POST/PUT requests to receive data
4. **Always return ResponseEntity** for proper HTTP status codes
5. **Use appropriate HTTP methods**:
   - GET: Retrieve data
   - POST: Create new resource
   - PUT: Update entire resource
   - PATCH: Partial update
   - DELETE: Remove resource

## Common Mistakes to Avoid

❌ Forgetting @RestController annotation
❌ Not using ResponseEntity for status codes
❌ Using wrong HTTP method (e.g., GET for creating data)
❌ Forgetting @RequestBody for POST/PUT
❌ Not handling 404 cases
❌ Mixing up @PathVariable and @RequestParam

✅ Always use @RestController
✅ Return ResponseEntity with proper status codes
✅ Use correct HTTP methods
✅ Add @RequestBody for data input
✅ Handle not found scenarios
✅ Use @PathVariable for IDs, @RequestParam for filters
