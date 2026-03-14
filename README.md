# Project7: PRD to Test Case Generation

## 📌 Project Overview
This project is a QA-focused tool to generate test cases from a Product Requirement Document (PRD). 

You provide a PRD, and the system creates structured test cases covering:
- Functional scenarios (happy path)
- Negative scenarios
- Validation rules
- Boundary and edge conditions
- Security and non-functional checks

## 🚀 How It Works
1. Read instructions from `prompts.md`.
2. Parse PRD requirements and flows.
3. Generate a test case matrix in markdown format.
4. Output test cases in `Login_Test_Cases.md`.

## 🧭 Example Output
The generated test cases include fields like:
- TID
- Category
- Description
- Pre-conditions
- Steps
- Expected behavior
- Priority

## 📁 Project Files
- `prompts.md`: Generation instructions and format.
- `Login_Test_Cases.md`: Generated test case matrix for the login feature.
- `README.md`: Simple project explanation (this file).

## 🧠 Simple Architecture Diagram
```mermaid
flowchart TD
    A[User provides PRD] --> B[Read prompts.md instructions]
    B --> C[Parse requirements and flows]
    C --> D[Generate test case matrix]
    D --> E[Write test cases to output file]
    E --> F[QA team reviews and executes tests]
```

## ✅ How to Use
1. Open `prompts.md` and ensure instructions are correct.
2. Paste your PRD text in the chat/task input.
3. Generate and review output file `Login_Test_Cases.md`.
4. Use test cases in your QA execution cycle.

## 📌 Notes
This project focuses on generating test cases from PRD content only. It does not implement the application itself.
