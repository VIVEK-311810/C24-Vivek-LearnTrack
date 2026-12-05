# LearnTrack [Student & Course Management System]

Console-based Student & Course Management System in Core Java.

## Structure

```
src/com/airtribe/learntrack/
├── Main.java          menu and entry point
├── entity/            Person, Student, Course, Enrollment
├── repository/        in-memory storage (Student, Course, Enrollment)
├── service/           business logic (Student, Course, Enrollment)
├── exception/         EntityNotFoundException, InvalidInputException
├── util/              IdGenerator, InputValidator
├── constants/         MenuOptions, AppConstants
└── enums/             EnrollmentStatus, CourseStatus
docs/                  Setup_Instructions.md, JVM_Basics.md, Design_Notes.md
```

## How to compile and run

```
javac -d out $(find src -name "*.java")
java -cp out com.airtribe.learntrack.Main
```
