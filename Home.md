# Overview
Compose Drill is an open-source Jetpack Compose project skeleton/template designed for Android developers. It provides a structured foundation to build Compose-based applications efficiently, integrating modern Android development best practices. This also ensures all the bets practices recommended by Google.

# Features
## 🏗️ MVVM Architecture
Implements Model-View-ViewModel (MVVM) to separate concerns and improve maintainability. Uses ViewModel to manage UI-related data in a lifecycle-conscious way. We have tried to bring a proper MVVM mechanism that properly works with other layers with respect to Data, Domain and UI layers.

![MVVM Architecture in Compose Drill](https://i.postimg.cc/CLrH2QHt/MVVM-architecture-1.png)

## 🏗️ Dependency Injection with Koin
Utilizes Koin, a lightweight DI framework, for easy and modular dependency management. Supports scoped dependencies and lazy injection.

## 🔐 Authentication Flow
Provides a structured authentication journey. Supports API-based authentication and future extensibility for third-party logins. We have provided a working mechanism where an user can signin and use the app like a production app. For this template we have used `https://dummyjson.com/` as a third party website that provides free API's.

## 🚀 Navigation Component
Added Jetpack Navigation Component for seamless screen transitions. This also handles proper back stack maintenance with the help of `NavHost` in Jetpack Compose.

## 🎨 UI Components
A collection of reusable Composable UI components, including:

* Dialogs & Bottom Sheets – Fully customizable with animation support.
* Layouts – Standardized design patterns for efficient UI structuring.
* Buttons & TextFields – Styled according to Material 3 guidelines.
* Typography & Theming – Ensures consistent branding across the app.

## 💾 State Management
Implements state hoisting for predictable UI behavior. Supports persistent state handling to retain UI state across configuration changes. Examples like state hoisting, state restore and other state management things are handled with proper care. Also device orientation reflections are properly addressed in this template.

## 📂 Project Structure

```bash
📂 compose-drill 
┣ 📂 data
┣ 📂 di
┣ 📂 domain
┣ 📂 navigation
┣ 📂 ui
┣ 📂 utils
┗ StarterApp
```

## 💻 Future Works
Till this date, we have done so many things, which you can find in our Project section of our repo. Though there are still lots of things that will be covered in future releases. Those are listed below,
* Unit Test
* Advanced Linting with Spotless
And so on.