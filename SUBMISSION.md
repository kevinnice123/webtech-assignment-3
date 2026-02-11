# Submission Instructions

## Project Completion Checklist

✅ All 5 questions implemented
✅ Bonus question implemented
✅ Proper package structure (controller and model packages for each question)
✅ All endpoints working with correct HTTP methods
✅ Appropriate HTTP status codes (200, 201, 204, 404)
✅ Sample data initialized in controllers
✅ README.md with all endpoints documented
✅ Testing guide included
✅ Postman collection included
✅ .gitignore file added

## Project Structure Summary

```
restful-api-assignment/
├── src/main/java/com/restapi/
│   ├── RestfulApiApplication.java (Main class)
│   ├── library/
│   │   ├── controller/BookController.java
│   │   └── model/Book.java
│   ├── student/
│   │   ├── controller/StudentController.java
│   │   └── model/Student.java
│   ├── restaurant/
│   │   ├── controller/MenuController.java
│   │   └── model/MenuItem.java
│   ├── ecommerce/
│   │   ├── controller/ProductController.java
│   │   └── model/Product.java
│   ├── task/
│   │   ├── controller/TaskController.java
│   │   └── model/Task.java
│   └── userprofile/
│       ├── controller/UserProfileController.java
│       └── model/UserProfile.java, ApiResponse.java
├── src/main/resources/
│   └── application.properties
├── pom.xml
├── README.md
├── TESTING_GUIDE.md
├── Postman_Collection.json
└── .gitignore
```

## Git Submission Steps

### Step 1: Initialize Git Repository (if not already done)
```bash
cd "c:\Users\Kevin\Desktop\the webtechassignment 3"
git init
```

### Step 2: Add Remote Repository
```bash
git remote add origin <YOUR_REPOSITORY_URL>
```

### Step 3: Create Branch with Your Student ID
```bash
git checkout -b restFull_api_<YOUR_STUDENT_ID>
```
Example: `git checkout -b restFull_api_12345`

### Step 4: Add All Files
```bash
git add .
```

### Step 5: Commit Changes
```bash
git commit -m "Complete RESTful API Assignment - All 6 Questions"
```

### Step 6: Push to Remote Repository
```bash
git push -u origin restFull_api_<YOUR_STUDENT_ID>
```

## Pre-Submission Testing

Before submitting, verify:

1. ✅ Application starts without errors
   ```bash
   mvn spring-boot:run
   ```

2. ✅ All endpoints are accessible
   - Test at least one endpoint from each question
   - Use Postman collection for quick testing

3. ✅ HTTP status codes are correct
   - GET: 200 OK or 404 Not Found
   - POST: 201 Created
   - PUT/PATCH: 200 OK or 404 Not Found
   - DELETE: 204 No Content or 404 Not Found

4. ✅ Sample data is loaded
   - Question 1: 3 books
   - Question 2: 5 students
   - Question 3: 8 menu items
   - Question 4: 10 products
   - Question 5: 3 tasks
   - Bonus: 3 user profiles

## Points Distribution

- Question 1 (Library): 20 points
- Question 2 (Student): 20 points
- Question 3 (Restaurant): 20 points
- Question 4 (E-Commerce): 25 points
- Question 5 (Task): 15 points
- Bonus (User Profile): 20 points
- **Total: 120 points**

## Grading Criteria

1. **Correct Implementation (60%)**
   - All endpoints work as specified
   - Proper request/response handling
   - Correct data models

2. **Code Quality (20%)**
   - Clean, readable code
   - Proper naming conventions
   - Good code organization
   - Appropriate comments

3. **HTTP Methods & Status Codes (10%)**
   - Correct use of GET, POST, PUT, DELETE, PATCH
   - Appropriate status codes (200, 201, 204, 404)

4. **Testing (10%)**
   - Evidence of testing all endpoints
   - Documentation of test results

## Important Notes

- ⚠️ Deadline: Next class at 17:59
- ⚠️ Branch name must be: `restFull_api_<YOUR_STUDENT_ID>`
- ⚠️ All code must be pushed to the branch before deadline
- ⚠️ Make sure to test the application before submission

## Contact Information

If you encounter any issues:
1. Check the TESTING_GUIDE.md
2. Review the README.md for endpoint documentation
3. Verify your Java version (must be 17 or higher)
4. Ensure Maven is properly installed

## Final Checklist Before Submission

- [ ] All 6 questions completed
- [ ] Application runs without errors
- [ ] All endpoints tested and working
- [ ] README.md reviewed
- [ ] Code is clean and well-commented
- [ ] Git branch created with correct naming
- [ ] All files committed and pushed
- [ ] Submission done before deadline

Good luck! 🚀
