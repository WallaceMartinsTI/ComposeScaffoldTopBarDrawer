# TopBar + Scaffold + Drawer Menu (Jetpack Compose)

This project is a simple and functional example of how to use **TopAppBar**, **Scaffold**, and **Navigation Drawer** with **Jetpack Compose (Material 3)** in an Android application.

The code was created based on a YouTube tutorial and is intended as a learning reference for developers who are starting with modern UI development using Jetpack Compose.

## 🎥 Reference Videos

- [Top Bar & Scaffold in Jetpack Compose](https://www.youtube.com/watch?v=laL2lAts_Rc)
- [Navigation Drawer in Jetpack Compose – Full Tutorial](https://www.youtube.com/watch?v=bs0mKjZ5pIs)

---

## ✨ Features

- ✅ Custom `TopAppBar` with:
    - Menu icon
    - Action icons (Notifications and Account)
    - Scroll behavior (`enterAlwaysScrollBehavior`)
- ✅ `Scaffold` as the main layout structure
- ✅ `ModalNavigationDrawer` (Drawer Menu)
- ✅ Drawer items using `NavigationDrawerItem`
- ✅ Scrollable content with `LazyColumn`
- ✅ Material 3 integration
- ✅ Clean and modern UI

---

## 🧱 Project Structure

- **MainActivity**
    - Theme setup
    - Root `Scaffold`
- **Screen**
    - Controls the `DrawerState`
    - Integrates `ModalNavigationDrawer`
    - Handles TopBar scroll behavior
- **TopBar**
    - Custom top app bar
    - Menu icon to open/close the drawer
- **DrawerContent**
    - Drawer menu layout
    - Navigation items with icons
- **ScreenContent**
    - Main screen content
    - Card list using `LazyColumn`

---

## 🧠 Key Concepts Used

- `Scaffold`
- `TopAppBar`
- `ModalNavigationDrawer`
- `rememberDrawerState`
- `rememberCoroutineScope`
- `nestedScroll`
- `LazyColumn`
- Material Design 3 (`material3`)

---

## 📸 UI Overview

- Rounded floating **TopAppBar**
- Side **Navigation Drawer** with:
    - Account
    - Notifications
    - Inbox
- Scrollable list of cards in the main content area
- TopAppBar reacts to scroll events

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/WallaceMartinsTI/ComposeScaffoldTopBarDrawer.git
