# Overview
Compose Drill is an open-source Jetpack Compose project skeleton/template designed for Android developers. It provides a structured foundation to build Compose-based applications efficiently, integrating modern Android development best practices. This also ensures all the bets practices recommended by Google.

# Features
## 🏗️ MVVM Architecture
Implements Model-View-ViewModel (MVVM) to separate concerns and improve maintainability. Uses ViewModel to manage UI-related data in a lifecycle-conscious way. 

## 🏗️ Dependency Injection with Koin
Utilizes Koin, a lightweight DI framework, for easy and modular dependency management. Supports scoped dependencies and lazy injection.

## 🔐 Authentication Flow
Provides a structured authentication journey. Supports API-based authentication and future extensibility for third-party logins.

## 🚀 Navigation Component
Added Jetpack Navigation Component for seamless screen transitions. Supports argument passing and deep linking.

## 🎨 UI Components
A collection of reusable Composable UI components, including:

* Dialogs & Bottom Sheets – Fully customizable with animation support.
* Layouts – Standardized design patterns for efficient UI structuring.
* Buttons & TextFields – Styled according to Material 3 guidelines.
* Typography & Theming – Ensures consistent branding across the app.

## 💾 State Management
Implements state hoisting for predictable UI behavior. Supports persistent state handling to retain UI state across configuration changes.

## 📂 Project Structure
`📂 compose-drill`
 `┣ 📂 data                  `
 `┣ 📂 di                    `
 `┣ 📂 domain                `
 `┣ 📂 navigation            `
 `┣ 📂 ui           `
 `┣ 📂 utils     `
 `┗ StarterApp`