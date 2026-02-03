# Project README: Annotation-Based Data Validation and JSON Serialization

This project implements a custom Java framework that utilizes **Type Annotations** and **Reflection** to perform automated data validation and object serialization into JSON format.

---

## 🛠 Project Components

The application is designed as a modular system where business logic objects are processed based on metadata defined via custom annotations.

### 1. Custom Annotations (`validation` package)

* **`@NotBlank`**: Restricts a field from containing empty strings or whitespace; available at runtime for fields.
* **`@NotNull`**: Ensures a field is not null; available at runtime for fields.
* **`@Range(min, max)`**: Validates that an integer field falls within the specified inclusive boundaries.

### 2. Validation Engine (`Validator.java`)

* **Reflection Logic**: Inspects object fields at runtime to detect the presence of validation annotations.
* **Constraint Enforcement**:
* Checks if `@NotNull` fields are non-null.
* Checks if `@NotBlank` fields contain non-empty strings.
* Verifies that `@Range` fields are within the `min` and `max` parameters.


* **Error Reporting**: Collects all validation failures into a list and throws a custom `ValidationException` containing all error messages if constraints are violated.

### 3. JSON Serialization (`JsonSerializer.java`)

* **Serialization Logic**: Converts Java objects into a JSON string representation.
* **Field Processing**: Iterates through fields, extracts their values via reflection, and formats them as key-value pairs separated by commas and enclosed in braces.

---

## 🚀 How to Use

### Setup & Annotation Application

1. **Define Entities**: Create your domain classes and apply the custom annotations to fields requiring validation.
```java
public class User {
    @NotBlank
    private String username;

    @Range(min = 18, max = 99)
    private int age;
}

```



### Execution Workflow

1. **Processing**: Use the `ObjectProcessor` class to handle an object.
2. **Validation**: The processor calls `Validator.validate(obj)`. If valid, it proceeds; otherwise, it handles the `ValidationException`.
3. **Serialization**: Upon successful validation, the processor calls `JsonSerializer.serialize(obj)` to generate the JSON output.
4. **Main Entry**: Run the `Main` class to execute test cases and view the serialized JSON results in the console.

---

## 📂 File Manifest

* **`NotBlank.java`, `NotNull.java`, `Range.java**`: Custom annotation definitions.
* **`Validator.java`**: Reflection-based validation logic.
* **`JsonSerializer.java`**: Object-to-JSON serialization logic.
* **`ObjectProcessor.java`**: Orchestrator for validation and serialization.
* **`Main.java`**: Application entry point and test cases.
