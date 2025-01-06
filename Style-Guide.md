This guide outlines the coding and structural conventions for the **Salone Bazaar** Flutter application, ensuring consistency and maintainability.

## Codebase Structure

The project follows a **mono-repo** approach, with packages for reusable components, domain models, and feature-specific implementations. Below is the detailed structure:

```
root
├── packages
│   ├── component_library       # Reusable UI components (buttons, modals, etc.)
│   ├── domain_models           # Type definitions for data models (e.g., Product, User)
│   ├── user_repository         # User-related API and data handling
│   ├── product_repository      # Product-related API and data handling
│   └── features
│       ├── product_list        # Feature for listing products (UI + State)
│       ├── user_profile        # Feature for managing user profile (UI + State)
│       ├── sign_in             # Sign-in screen (UI + State)
│       ├── sign_up             # Sign-up screen (UI + State)
│       └── ...                 # Additional feature modules
├── main_app                    # The main app connects all features and packages
└── README.md                   # Project documentation
```

### **Key Points**:

- **Packages Directory:** Contains mono-repo packages for reusable logic and UI components.
- **Features Directory:** Each feature module is self-contained, including its UI, state management, and logic.
- **Main App:** Serves as the entry point and integrates packages and features.

---

## Flutter/Dart Code Style

We follow Dart's recommended coding guidelines, with some additional project-specific conventions.

### **General Rules**

1. **Naming Conventions:**

   - Classes, enums: `PascalCase` (e.g., `UserProfileScreen`)
   - Variables, methods: `camelCase` (e.g., `fetchProducts()`)

2. **File Structure:**

   - Feature-related files (UI, state, widgets) should be organized in their respective directories under `packages/features`.
   - Reusable components must live in `packages/component_library`.

3. **Widget Composition:**

   - Use small, composable widgets for better readability and testability.
   - Example:
     ```dart
     // Good Example
     class ProductListTile extends StatelessWidget {
       final Product product;

       const ProductListTile({required this.product});

       @override
       Widget build(BuildContext context) {
         return ListTile(
           title: Text(product.name),
           subtitle: Text('\$${product.price.toStringAsFixed(2)}'),
         );
       }
     }
     ```

4. **State Management:**

   - Each feature can use its preferred state management approach (e.g., `change notifier`, `riverpod`, `bloc`), but it must be contained within the feature folder.
   - State classes should be separated from UI components.

### **Project-Specific Guidelines**

1. **Keep Features Isolated:**

   - Features should not depend on each other directly. Communication happens through main app which is glue everything together.

2. **Centralized Domain Models:**

   - Place shared types (e.g., `User`, `Product`) in `packages/domain_models`.

3. **Error Handling:**

   - Use `try-catch` blocks around API calls and provide meaningful error messages for the user.

4. **Encapsulation with ********`src`******** Directory:**

   - All internal classes, methods, and files should reside in the `src` directory within a package.

   - Only expose necessary APIs via a single entry point (e.g., `lib/component_library.dart`).

   - Example:

     ```dart
     // lib/component_library.dart
     export 'src/button.dart';
     export 'src/modal.dart';
     ```

   - Consumers of the package will only import the public API:

     ```dart
     import 'package:component_library/component_library.dart';
     ```

5. **Documentation:**

   - Add comments for complex logic and public methods/classes.
   - Example:
     ```dart
     /// Fetches a list of products from the API.
     Future<List<Product>> fetchProducts() async {
       // API logic here
     }
     ```

By adhering to this style guide, we ensure that the Salone Bazaar codebase remains clean, modular, and maintainable for all contributors.

