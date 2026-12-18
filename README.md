# ATM Machine — Desktop Banking Simulator

A graphical desktop application built in **Java** that simulates how a real Automated Teller Machine (ATM) works. Designed with an interactive visual interface, it allows everyday users to log in and manage their banking activities while giving administrators a separate portal to oversee accounts and add new admins.

---

## What This Project Does 

Instead of running in a plain black-and-white text terminal, this project works like a real desktop app with buttons, icons, animations, and separate screens for different tasks:

* **Welcome Screen:** Opens with an animated ATM launch screen before taking you into the system.
* **Separate User & Admin Logins:** Keeps regular account holders and system administrators separated through two dedicated login portals.
* **Interactive Dashboard:** Acts as the main home screen where users navigate available ATM features *(e.g., [list your exact actions here, such as checking balance, withdrawing cash, depositing funds, or printing receipts])*.
* **User Account Management:** Displays and manages customer profile information, with support for record actions such as printing or removing entries.
* **Administrator Controls:** Allows authorized admins to register and add new administrators to the system.
* **Project Credits:** Includes a dedicated contribution screen recognizing the work behind the application.

---

## How the System Is Organized

| Component | Files Included | What It Does |
| :--- | :--- | :--- |
| **Welcome & Credits** | `Splash.java`, `Contribution.java` | Displays the startup animation and project contribution details. |
| **Login System** | `UserLogin.java`, `AdminLogin.java` | Verifies credentials separately for customers and administrators. |
| **Core Features** | `Dashboard.java`, `UserInfo.java` | Handles the main ATM menu and user account details. |
| **Admin Tools** | `AddAdmin.java`, `AddNewAdmin.java` | Allows existing admins to add new administrator accounts. |
| **Data Storage** | `credentials.txt`, `admin_credentials.txt`, `UserInfo.txt` | Stores login credentials and user account records locally in text files. |
| **Visuals & Icons** | `atm.gif`, `atm2.png`, `Media.jpeg`, `icons/` | Provides animations, backgrounds, and button graphics (home, login, print, delete). |
| **Documentation** | `Updated GUI Based GroupWork Evaluation_CO3_Approved_Summer 23-24.docx` | Course group work evaluation document for the project. |

---

## Technologies Used

* **Language:** Java
* **Interface:** Java Graphical User Interface (GUI) with custom images, GIFs, and icons
* **Data Storage:** Local file handling (`.txt` files) — no external database setup required

---

## How to Run This Project

1. **Download & Extract:** Download `Java.zip` from this repository and unzip it on your computer.
2. **Install Java:** Make sure the **Java Development Kit (JDK)** is installed on your machine.
3. **Open the Folder:** Navigate into the `ATM Machine` folder inside the extracted files.
4. **Compile & Launch:** Open a terminal/command prompt inside the `ATM Machine` folder and run:
   ```bash
   javac *.java
   java Splash
