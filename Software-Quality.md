# **Software Quality**

## 1. Naming Standards

To ensure consistency and readability in the codebase, the project follows the **PSR-12 coding standard for PHP**. PSR-12 is an official coding style guide defined by the PHP Framework Interoperability Group (PHP-FIG) and is widely used in modern PHP projects, including those built with the Laravel framework.

Using a standardized naming convention helps maintain a clean and understandable code structure, especially in collaborative environments where multiple developers contribute to the same project.

The following naming conventions will be applied throughout the project:

<br>

### Classes

Classes will follow the PascalCase naming convention.

Example: ``UserController``, ``PetController``, ``MedicalRecordService``.

<br>

### Methods and Functions

Methods and functions will use camelCase.

Example: ``createAppointment()``, ``registerPet()``, ``sendReminder()``.

<br>

### Variables

Variables will also use camelCase.

Example: ``$petSpecies``, ``$appointmentDate``, ``$ownerName``.

<br>

### Database Tables

Database tables will follow snake_case and plural naming.

Example: ``users``, ``pets``, ``medical_records``, ``appointments``.

<br>

### Database Columns

Columns will follow snake_case.

Example: ``pet_name``, ``owner_id``, ``appointment_date``.

<br>

Following PSR-12 ensures that the code remains consistent, readable, and aligned with best practices used in the PHP and Laravel communities.

**_reference:_** https://www.php-fig.org/psr/psr-12/

***

## 2. Static Code Analysis

The project uses Laravel Pint as the main tool for static code analysis and code formatting.

Laravel Pint is the official code style tool provided by the Laravel framework. It automatically checks and formats the code according to the PSR-12 coding standard, ensuring that all files maintain a consistent style.

Laravel Pint was selected because:

- It is the official formatter recommended by Laravel.

- It enforces PSR-12 standards automatically.

- It can automatically correct formatting issues, improving developer productivity.

- It helps maintain a clean and consistent codebase.

- The tool will be installed as a development dependency and executed regularly to verify that the project follows the defined coding standards.

**_Example command:_**

`./vendor/bin/pint`

This allows the team to detect and fix formatting issues automatically before merging new code into the main branches.

**_Reference:_** https://laravel.com/docs/pint

***

## 3. Git Branching Strategy

To manage collaboration and maintain a stable development workflow, the project follows a custom branching strategy inspired by GitFlow.

The repository will contain two main branches:

<br>

### Main

- Contains the stable and production-ready version of the system.

- Only tested and approved features are merged into this branch.

<br>

### Develop

- Used as the main integration branch for ongoing development.

- New features are merged here after review.

Each team member will develop their tasks in a separate feature branch created from the develop branch.

The naming convention for feature branches will be: `feature/member-name`

**_Example:_**

`feature/mariana`
`feature/juan-manuel`

<br>

The workflow is the following:

1. Create a feature branch from develop.

2. Implement the assigned functionality.

3. Push the branch to the repository.

4. Open a Pull Request to merge into develop.

5. Another team member reviews the code.

6. After approval and successful pipeline checks, the branch is merged into develop.

7. Periodically, develop will be merged into main when a stable version is ready.

<br>

This strategy helps maintain organized development, reduces merge conflicts, and ensures that new features are reviewed before being integrated into the main codebase.

***

## 4. Continuous Integration Pipeline

***

## 5. Security and Vulnerability Analysis

To ensure the security of the project and its dependencies, the repository uses GitHub Dependabot.

Dependabot automatically scans the project’s dependencies for known vulnerabilities and security issues. When a vulnerability is detected, Dependabot creates a Pull Request suggesting an updated version of the affected dependency.

This allows the development team to:

- Detect security vulnerabilities early.

- Keep dependencies up to date.

- Reduce potential security risks in the application.

Dependabot works directly within GitHub and integrates seamlessly with the repository workflow.

**_Reference:_** https://docs.github.com/en/code-security/dependabot