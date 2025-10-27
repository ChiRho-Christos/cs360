# CS 360 - Mobile Architecture & Programming Portfolio

**Student:** Christos Nikitopoulos  
**Course:** CS-360-10411-M01 Mobile Architect & Programming  
**Term:** 2025 C-5 (Sep - Oct)  
**Institution:** Southern New Hampshire University

---

## Project Three: Inventory Tracker Application

### Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?

The Inventory Tracker app was developed to address the needs of small business owners and warehouse managers who require efficient, mobile inventory management. The primary goals were to create a functional Android application that enables users to track inventory items with essential details including item name, SKU code, quantity, and storage location. 

The app needed to support full CRUD operations (Create, Read, Update, Delete) while maintaining data persistence through a SQLite database. Additionally, the app was required to implement a secure login system for user authentication and provide SMS notifications for low inventory alerts. This app addresses the critical user need for on-the-go inventory access, proactive low-stock notifications, and secure data management without requiring desktop computers or extensive training.

---

### What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?

**Necessary Screens and Features:**

The app consists of two primary screens designed to support user needs efficiently:

1. **Login Screen:** Features a clean, professional layout with Material Design components including TextInputLayout fields for username and password entry. The password field includes a toggle to show/hide text for user convenience. A prominent "Login" button and a secondary "Create Account" option provide clear paths for both new and returning users.

2. **Inventory Display Screen:** Utilizes a RecyclerView with a grid layout to display inventory items in an organized, scannable format. Column headers (Item Name, SKU, Quantity, Location) provide immediate context. A Floating Action Button (FAB) enables quick item addition, while individual row clicks allow for intuitive editing. An SMS notification toggle at the bottom gives users clear control over alert preferences.

**User-Centered Design Approach:**

My UI designs kept users in mind through several key decisions. I implemented Material Design guidelines to create a familiar, professional appearance that Android users expect. Color choices used high contrast (primary blue #2196F3 and secondary green #4CAF50) to ensure readability and visual hierarchy. The grid layout with clear headers makes scanning multiple items effortless, addressing the need for quick information access during busy work hours.

Interactive elements were sized appropriately for touch input (minimum 48dp touch targets), and destructive actions like deletion required confirmation dialogs to prevent accidental data loss. The SMS toggle was positioned prominently but separated from the main data grid, making it easy to find without cluttering the primary interface.

**Why the Designs Were Successful:**

These designs were successful because they prioritized efficiency and clarity over unnecessary features. The two-screen architecture minimizes navigation complexity—users can access their entire inventory within two taps from launch. The consistent visual language, clear labeling, and logical information architecture reduce cognitive load, enabling users to complete tasks quickly without training or confusion.

---

### How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?

**Development Approach:**

I approached the coding process systematically, breaking the project into manageable components that aligned with the Model-View-Controller (MVC) architectural pattern. I began by establishing the data layer with the DatabaseHelper class, ensuring the foundation of persistent storage was solid before building the UI and business logic.

**Key Techniques and Strategies:**

1. **Incremental Development:** Rather than attempting to build everything at once, I developed and tested each feature independently. I started with basic database operations (create tables, insert data), then added login functionality, followed by CRUD operations, and finally implemented SMS notifications.

2. **Separation of Concerns:** I maintained clear boundaries between different components. The DatabaseHelper class handles all database operations, Activity classes manage UI and user interactions, and inner adapter classes handle RecyclerView display logic. This separation made debugging easier and improved code maintainability.

3. **Comprehensive Documentation:** I employed extensive inline comments throughout the codebase, using JavaDoc-style documentation for methods to explain parameters, return values, and purpose. This practice not only aids future maintenance but also helped clarify my thinking during development.

4. **Industry-Standard Naming Conventions:** I consistently used camelCase for methods and variables, PascalCase for classes, and UPPER_SNAKE_CASE for constants. This consistency improves code readability for anyone reviewing the project.

**Future Application:**

These techniques are universally applicable to software development. The incremental approach reduces risk by identifying issues early in isolated components rather than discovering them in a complex, integrated system. Separation of concerns makes codebases more maintainable and testable, while comprehensive documentation becomes increasingly valuable as projects grow in complexity or when working in team environments.

---

### How did you test to ensure your code was functional? Why is this process important, and what did it reveal?

**Testing Approach:**

I employed a multi-layered testing strategy using Android Studio's built-in emulator:

1. **Unit-Level Testing:** I tested individual database methods by adding, retrieving, updating, and deleting records, then verifying results through the UI display and Toast messages.

2. **Integration Testing:** I tested the flow between components, such as creating an account in the login activity and verifying the data appeared correctly in the database, or adding an inventory item and confirming it displayed properly in the RecyclerView.

3. **User Journey Testing:** I simulated complete user workflows from app launch through various tasks (create account → login → add items → edit quantities → enable SMS → trigger alert → delete items).

4. **Permission Testing:** I specifically tested both SMS permission scenarios: granting permission and verifying alerts functioned, then denying permission and confirming the app continued operating normally without the SMS feature.

5. **Persistence Testing:** I repeatedly closed and reopened the app to verify data persistence worked correctly across sessions.

**Why This Process is Important:**

This testing process is critical because it reveals issues that aren't apparent during development. Code that compiles successfully may still fail at runtime due to null pointer exceptions, incorrect logic, or unexpected user input. Testing validates that the application behaves correctly under both normal and edge-case conditions.

**What Testing Revealed:**

The testing process revealed several important issues:
- Initial implementation didn't handle null values from EditText fields gracefully, requiring null-safe checks
- The SMS permission check needed to be performed when toggling the switch AND when actually sending messages
- RecyclerView adapter position handling required getBindingAdapterPosition() to avoid index-out-of-bounds exceptions
- Database cursor objects needed explicit closing to prevent memory leaks

Each discovered issue led to defensive programming practices that made the final application more robust and user-friendly.

---

### Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?

**Key Challenge:**

The most significant innovation occurred when implementing the SMS notification system to meet the requirement that "the app should continue to function without this feature" if permission was denied. The challenge was creating a seamless user experience that gracefully handled both permission states without creating confusion or breaking functionality.

**Innovative Solution:**

Rather than implementing a one-time permission request at app launch (which users might dismiss without understanding its purpose), I created a persistent, user-controlled toggle switch with contextual permission requests. When users enable the SMS toggle, they see Android's permission dialog with clear context about why the permission is needed. If denied, the toggle automatically returns to the off position with a toast message explaining the app will continue working without notifications.

This approach innovates on standard permission handling in several ways:

1. **User Control:** Users decide when to grant permission rather than being prompted immediately on first launch
2. **Contextual Understanding:** The permission request happens when users actively engage with the notification feature
3. **Graceful Degradation:** The toggle provides persistent visual feedback about notification status
4. **Reversible Decision:** Users can change their mind at any time

**Additional Innovation:**

I also implemented dual-use dialogs for both adding and editing items. Rather than creating separate activities, I reused the same dialog layout, pre-filling fields when editing. This reduced code duplication and provided users with a consistent interface.

---

### In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?

**Strongest Component: Database Architecture & Implementation**

The DatabaseHelper class represents my strongest demonstration of knowledge, skills, and experience in this project. This component showcases several areas of expertise:

**1. Proper SQLite Implementation:**  
I correctly extended SQLiteOpenHelper and implemented the required onCreate() and onUpgrade() methods, demonstrating understanding of the Android database lifecycle. The database version management ensures future schema updates can be handled gracefully.

**2. Comprehensive CRUD Operations:**  
The helper class provides complete, well-documented methods for all database operations. Each method follows best practices: using ContentValues for insertions/updates, parameterized queries to prevent SQL injection, proper resource management by closing database connections, and returning appropriate values that allow calling code to verify operation success.

**3. Security Considerations:**  
I implemented parameterized queries throughout (using "?" placeholders with argument arrays) rather than string concatenation, protecting against SQL injection attacks. This demonstrates understanding of secure database interaction.

**4. Separation of User and Application Data:**  
The design includes two distinct tables (users for authentication, inventory for application data) with appropriate column definitions and constraints (UNIQUE on username, NOT NULL on required fields), showing database normalization understanding.

**5. Thoughtful Method Design:**  
Methods like checkUsernameExists() and validateLogin() are single-purpose and well-named, making the class easy to use and maintain. The inclusion of both specific update methods (updateInventoryQuantity) and comprehensive update methods (updateInventoryItem) provides flexibility for different use cases.

**6. Complete Documentation:**  
Every method includes JavaDoc comments explaining parameters, return values, and purpose, demonstrating professional documentation practices.

This component synthesizes theoretical database knowledge with practical Android implementation, security awareness, and professional coding practices, making it the strongest demonstration of my technical capabilities in this project.

---

## Repository Contents

- `Christos_InventoryApp_Project_3.zip` - Complete Android Studio project with source code, UI designs, and all resources

---

## Technologies Used

- **Language:** Java
- **IDE:** Android Studio
- **Database:** SQLite
- **UI Framework:** Material Design Components
- **Architecture:** Model-View-Controller (MVC)
- **Minimum SDK:** API 21 (Android 5.0 Lollipop)
- **Target SDK:** API 34 (Android 14)

---

## Key Features

- Secure user authentication with database storage
- Full CRUD operations for inventory management
- Persistent SQLite database
- SMS notifications with permission handling
- Material Design UI with RecyclerView
- Low inventory alert system (threshold: 5 items)
- Responsive grid layout with clear headers
- Confirmation dialogs for destructive actions
- Graceful handling of denied permissions

---

## Contact

**Christos Nikitopoulos**  
Southern New Hampshire University  
CS-360: Mobile Architecture & Programming
