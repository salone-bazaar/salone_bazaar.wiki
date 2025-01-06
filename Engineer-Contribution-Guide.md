Thank you for your interest in contributing to the Salone Bazaar project! As an engineer, your skills are vital to building and improving the platform. Follow this guide to understand how you can effectively contribute.

## **Prerequisites**

Ensure you have the following installed on your system:

- **Flutter SDK**: [Download here](https://flutter.dev/docs/get-started/install)
- **Dart**: Comes bundled with Flutter.
- **Firebase CLI**: [Install Firebase CLI](https://firebase.google.com/docs/cli#install_the_firebase_cli)
- **Node.js**: [Download here](https://nodejs.org/)
- **Git**: [Download here](https://git-scm.com/)
- **Code Editor**: VS Code or any editor of your choice.

## Getting Started

### 1. Clone Repositories
Salone Bazaar consists of two separate repositories:
1. **Frontend Repository:** `salone_bazaar`
2. **Backend Repository:** `salone_bazaar_backend`

You need to clone both repositories to work on the project.

#### Clone the Repositories
```bash
# Clone the frontend repository
git clone https://github.com/osmanbah441/salone_bazaar.git

# Clone the backend repository
git clone https://github.com/osmanbah441/salone_bazaar_backend.git
```

### 2. Set Up Your Development Environment
Ask the project maintainer for the `.env` file containing sensitive configuration (Firebase credentials, API keys, etc.) and place it in the appropriate directories.

#### Frontend Setup
1. Navigate to the `salone_bazaar` directory.
   ```bash
   cd salone_bazaar
   ```
2. Install dependencies using Flutter.
   ```bash
   flutter pub get
   ```
3. Run the application.
   ```bash
   flutter run
   ```

#### Backend Setup
1. Navigate to the `salone_bazaar_backend` directory.
   ```bash
   cd salone_bazaar_backend
   ```
2. Start the Firebase emulators for local testing.
   ```bash
   firebase emulators:start
   ```

## Contribution Workflow

### 1. Select an Issue
Check the **[Issues](https://github.com/osmanbah441/salone_bazaar/issues)** page and **[Backend Issues](https://github.com/osmanbah441/salone_bazaar_backend/issues)** page to find something you’d like to work on. Feel free to ask for clarification or suggest your own ideas.

### 2. Create a Branch
Create a new branch for your feature or bug fix.
```bash
git checkout -b feature/your-feature-name
```

### 3. Make Changes
Implement your feature or fix the issue. Ensure your code adheres to the project's [Style Guide](https://github.com/osmanbah441/salone_bazaar/wiki/Style-Guide).

### 4. Test Your Changes
- Test the **frontend** using Flutter’s built-in testing tools.
- Test the **backend** by using the Firebase emulator environment to ensure no breaking changes.

### 5. Commit and Push
1. Commit your changes with a meaningful message.
   ```bash
   git commit -m "Add feature: your-feature-name"
   ```
2. Push your branch to the repository.
   ```bash
   git push origin feature/your-feature-name
   ```

### 6. Create a Pull Request
Go to the repository on GitHub and create a pull request (PR). Ensure you:
- Clearly describe the changes made.
- Link the issue being resolved.
- Request a review from the maintainers.
- A maintainer or reviewer will review your pull request.
- Be responsive to feedback and make necessary changes.
- Once approved, your changes will be merged into `main`.

## Coding Standards
- Follow the project’s [Style Guide](https://github.com/osmanbah441/salone_bazaar/wiki/Style-Guide)
- Write clean, modular, and reusable code.
- Add comments to explain complex logic.


## Testing

### Frontend Testing
- Run unit and widget tests using the Flutter testing framework.

### Backend Testing
- Use Firebase emulators to simulate backend behavior.
- Ensure data flows and API endpoints work as expected.

```bash
firebase emulators:start
```

## Need Help?
If you have questions or run into issues, feel free to:
- Open a **discussion** in the repository.

We appreciate your contributions and look forward to building something amazing together!
