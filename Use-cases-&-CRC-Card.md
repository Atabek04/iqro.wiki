# Stage 2. **Capstone Project Use Cases**

## 📃 **Requirements for Iqro LMS**

### **Functional Requirements**

1. **Course Creation and Management**
    - Instructors can create courses and organize them into modules.
    - Instructors can upload various content types (e.g., videos, PDFs, text).
    - Courses, modules and contents can be edited, published, or unpublished.
2. **Learner Management**
    - Learners can create and manage their profiles.
    - Administrators can manage user registrations and group enrollments.
    - System tracks and displays learner progress through courses.
3. **Assessment and Evaluation**
    - Instructors and admins can create and manage quizzes and exams
    - Automated grading for objective questions (e.g., multiple-choice).
    - Instructors can provide personalized feedback or comment on assignments

### **Non-Functional Requirements**

1. **Usability**
    - The system should have an intuitive user interface for ease of use by learners, instructors, and administrators.
2. **Performance**
    - The system should support concurrent access by multiple users without significant degradation in performance.
3. **Security**
    - Ensure data protection through authentification and authorization mechanisms.
    - Encrypt password to protect learner and instructor information.

---

## 👤 **Use Cases for Iqro LMS**

### **1. Course Creation and Management**

- **Use Case: Create Course**
    - **Actor**: Instructor
    - **Description**: Instructor creates a new course, adds modules, and uploads content.
    - **Preconditions**: Instructor is logged into the system.
    - **Postconditions**: New course is created and saved in the system.
- **Use Case: Organize Content**
    - **Actor**: Instructor
    - **Description**: Instructor organizes uploaded content into modules or units.
    - **Preconditions**: Instructor is logged into the system.
    - **Postconditions**: Course content is organized into structured modules.

### **2. Learner Management**

- **Use Case: Track Progress**
    - **Actor**: Learner, Instructor
    - **Description**: System tracks learner's progress through the course.
    - **Preconditions**: Learner is enrolled in a course.
    - **Postconditions**: Progress data is updated and displayed.

### **3. Assessment and Evaluation**

- **Use Case: Create Quiz**
    - **Actor**: Instructor
    - **Description**: Instructor creates a quiz for a course.
    - **Preconditions**: Instructor is logged into the system.
    - **Postconditions**: New quiz is created and saved in the course.
- **Use Case: Submit Assignment**
    - **Actor**: Learner
    - **Description**: Learner submits an assignment for evaluation.
    - **Preconditions**: Learner is logged into the system and enrolled in the course.
    - **Postconditions**: Assignment is submitted for grading.
- Use Case: Generating Certificate
    - Actor: Learner
    - Description: Learner will get certificicate after compliting the course
    - **Preconditions**: Learner is logged into the system and enrolled in the course.
    - **Postconditions**: Certificate is available for downloading.

---

## 🧊 **Objects, Classes, and Relationships**

### **Key Objects and Classes**

- 👤 **User Class**
    - **Attributes**: userID, name, email, password, role (Instructor/Learner/Administrator)
    - **Methods**: register(), login(), logout(), updateProfile()
- 📖 **Course Class**
    - **Attributes**: courseID, title, description, modules[]
    - **Methods**: createCourse(), editCourse(), publishCourse(), addModule()
- 📁 **Module Class**
    - **Attributes**: moduleID, title, content[]
    - **Methods**: addContent(), editContent()
- 📄 **Content Class**
    - **Attributes**: contentID, contentType, contentData
    - **Methods**: uploadContent(), editContent()
- ⌛ **Quiz Class**
    - **Attributes**: quizID, questions[], moduleID
    - **Methods**: createQuiz(), addQuestion(), gradeQuiz()
- 📝 **Assignment Class**
    - **Attributes**: assignmentID, moduleID, submissionDate, grade
    - **Methods**: submitAssignment(), gradeAssignment()

### **Relationships**

- **User** and **Course**: Many-to-Many
- **Instructor** creates **Course**
- **Course** contains multiple **Modules**
- **Module** contains multiple **Content**
- **Course** has many **Quizzes** and **Assignments**
- **Administrator** generates **Reports**

---

## 🃏 **CRC Cards**

### **User Class CRC Card**

- **Responsibilities**:
    - Register users
    - Handle login/logout
    - Update user profiles
- **Collaborators**:
    - Course (for enrollment)
    - Assignment (for submissions)
    - Quiz (for taking quizzes)

### **Course Class CRC Card**

- **Responsibilities**:
    - Create and manage courses
    - Organize modules and content
- **Collaborators**:
    - Module (for organizing content)
    - User (instructor for creation, learner for enrollment)

### **Module Class CRC Card**

- **Responsibilities**:
    - Add and organize content
- **Collaborators**:
    - Content (for uploading and managing)


![crc_card](https://i.ibb.co.com/TT7jVFh/crc-card.png)