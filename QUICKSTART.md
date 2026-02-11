# 🚀 Quick Start Guide

## Get Started in 3 Steps

### Step 1: Run the Application
```bash
mvn spring-boot:run
```
Wait for: "Started RestfulApiApplication"

### Step 2: Test an Endpoint
Open browser or Postman:
```
http://localhost:8080/api/books
```
You should see 3 books!

### Step 3: Import Postman Collection
1. Open Postman
2. Import `Postman_Collection.json`
3. Test all 48 endpoints!

---

## 📚 Quick Reference

### All Base URLs
```
Library:      http://localhost:8080/api/books
Student:      http://localhost:8080/api/students
Restaurant:   http://localhost:8080/api/menu
E-Commerce:   http://localhost:8080/api/products
Task:         http://localhost:8080/api/tasks
User Profile: http://localhost:8080/api/users
```

### Quick Test Commands (Browser)
```
GET All Books:
http://localhost:8080/api/books

GET All Students:
http://localhost:8080/api/students

GET All Menu Items:
http://localhost:8080/api/menu

GET All Products:
http://localhost:8080/api/products

GET All Tasks:
http://localhost:8080/api/tasks

GET All Users:
http://localhost:8080/api/users
```

### Sample POST Request (Postman)
```
URL: http://localhost:8080/api/books
Method: POST
Headers: Content-Type: application/json
Body:
{
  "title": "Test Book",
  "author": "Test Author",
  "isbn": "123456789",
  "publicationYear": 2024
}
```

---

## 📖 Documentation Files

| File | Purpose |
|------|---------|
| `README.md` | Complete API documentation |
| `TESTING_GUIDE.md` | How to test all endpoints |
| `SUBMISSION.md` | Git submission instructions |
| `ANNOTATIONS_GUIDE.md` | Spring Boot annotations reference |
| `PROJECT_SUMMARY.md` | Project overview and stats |
| `Postman_Collection.json` | Import into Postman |

---

## 🎯 What's Implemented

✅ **Question 1**: Library API (5 endpoints)
✅ **Question 2**: Student API (6 endpoints)
✅ **Question 3**: Restaurant API (8 endpoints)
✅ **Question 4**: E-Commerce API (11 endpoints)
✅ **Question 5**: Task API (8 endpoints)
✅ **Bonus**: User Profile API (10 endpoints)

**Total: 48 endpoints across 6 APIs**

---

## 🔧 Troubleshooting

### Port 8080 Already in Use?
Edit `src/main/resources/application.properties`:
```properties
server.port=8081
```

### Maven Not Found?
Install Maven or use IDE's built-in Maven

### Java Version Error?
Ensure Java 17+ is installed:
```bash
java -version
```

---

## 📝 Quick Submission

```bash
# 1. Create branch with your student ID
git checkout -b restFull_api_YOUR_STUDENT_ID

# 2. Add all files
git add .

# 3. Commit
git commit -m "Complete RESTful API Assignment"

# 4. Push
git push -u origin restFull_api_YOUR_STUDENT_ID
```

---

## 🎉 You're All Set!

1. ✅ Run the application
2. ✅ Test endpoints
3. ✅ Review documentation
4. ✅ Submit before deadline

**Need Help?** Check the other documentation files!

---

**Happy Coding! 🚀**
