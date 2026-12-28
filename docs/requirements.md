# College FAQ Helper – Requirements

## 1. Functional Requirements

1. Students should be able to register and log in.
2. Students should be able to ask college-related questions.
3. The system should provide answers in Tamil and English.
4. Students should be able to view college holidays, events and announcements.
5. Students should be able to view department-wise and year-wise fee structures.
6. Students should be able to view placement information.
7. Staff should be able to add, edit and update FAQs.
8. Staff should be able to manage announcements and events.
9. Staff should be able to update placement information.
10. Students should be able to provide feedback on answers.

## 2. Non-Functional Requirements

1. The system should display answers within 5 seconds.
2. The application should be easy to use.
3. Student information should be kept secure.
4. The system should provide accurate information from approved college data.
5. The application should support Tamil and English.
6. The system should be accessible through a web browser.
7. Only authorized staff should be allowed to update college information.

## 3. User Stories

### User Story 1 – Student Login

As a student, I want to log in to the application, so that I can access college information.

### User Story 2 – Ask College Questions

As a student, I want to ask college-related questions in Tamil or English, so that I can get information quickly in my preferred language.

### User Story 3 – View Placement Information

As a student, I want to view placement company details, campus drive dates and eligibility criteria, so that I can prepare for placement opportunities.

## 4. Acceptance Criteria

### Student Login
- Student should be able to log in using valid credentials.
- An error message should appear for invalid credentials.

### College FAQ
- Students should receive answers from approved college information.
- Answers should be displayed within 5 seconds as a target.
- Unavailable answers should display: "We will inform you later."

### Language Support
- Students should be able to ask questions in Tamil and English.
- Answers should be provided in the appropriate language.

### Placement Information
- Students should be able to view company details and campus drive dates.
- Students should be able to check eligibility criteria.

## 5. Test Scenarios

| Test Case | Expected Result |
|---|---|
| Student enters valid login details | Login successful |
| Student enters invalid password | Error message displayed |
| Student submits empty login fields | Validation message displayed |
| Student asks a college question in English | English answer displayed |
| Student asks a college question in Tamil | Tamil answer displayed |
| Student asks an unavailable question | "We will inform you later." displayed |
| Student views placement details | Placement information displayed |
| Student views fee structure | Department-wise and year-wise fees displayed |