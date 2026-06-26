# Phishing Simulation & Credential Harvesting Demonstration

> **⚠️ DISCLAIMER: STRICTLY FOR EDUCATIONAL PURPOSES ONLY**
> 
> This project was created solely for educational purposes, cybersecurity awareness, and authorized simulations. It is designed to demonstrate how threat actors use deceptive user interfaces to harvest credentials. 
> 
> **Do not use this code to target or deceive individuals.** The creator assumes no responsibility for any misuse or damage caused by this software. By using this repository, you agree to use it only in safe, authorized, and legal environments.

## 📖 Project Overview

This project is an educational phishing simulation that demonstrates the mechanics of a credential harvesting attack. It features a highly realistic, deceptive enterprise Single Sign-On (SSO) portal designed to trick users into submitting their sensitive information. 

The project highlights the importance of digital identity verification and serves as a practical tool for teaching users how to identify social engineering threats and malicious UI patterns.

## ✨ Features

*   **Realistic UI/UX:** Utilizes modern web design principles, including glassmorphism, custom CSS properties, and micro-animations, to mimic a legitimate enterprise portal.
*   **Credential Harvesting Backend:** A lightweight PHP script that intercepts form submissions and processes the data.
*   **Local Logging:** Safely logs simulated victim data (Full Name, Email, Phone, Username, Password) into a local, timestamped text file (`credentials.txt`) to demonstrate data exfiltration.
*   **Success Redirection:** Simulates a successful login by displaying an authentication confirmation screen to avoid raising immediate suspicion from the "victim."

## 🛠️ Technologies Used

*   **Frontend:** HTML5, CSS3 (Vanilla)
*   **Backend:** PHP
*   **Storage:** Local Text File (`.txt`)

## 🚀 Setup Instructions

To run this simulation locally, you will need a local web server environment that supports PHP (such as [XAMPP](https://www.apachefriends.org/index.html), WAMP, or MAMP).

1.  **Clone or Download the Repository:**
    Download the project files to your computer.
2.  **Move to Web Directory:**
    Move the project folder into your web server's document root:
    *   For XAMPP: `C:\xampp\htdocs\`
    *   For MAMP: `/Applications/MAMP/htdocs/`
3.  **Start the Server:**
    Open your web server control panel and start the **Apache** service.
4.  **Run the Simulation:**
    Open your web browser and navigate to the project directory (e.g., `http://localhost/Phishing_Simulation/index.html`).
5.  **Test the Capture:**
    Enter some fake credentials into the portal and submit the form.
6.  **View the Logs:**
    Open the `credentials.txt` file in the project directory to see the timestamped, captured data.

## 🛡️ Mitigation & Defense

To defend against attacks modeled in this simulation, organizations should implement:
*   **Multi-Factor Authentication (MFA):** Especially hardware security keys (FIDO2), which are highly resistant to phishing.
*   **User Awareness Training:** Educating users to inspect URLs and recognize anomalous login prompts.
*   **Email Security:** Implementing SPF, DKIM, DMARC, and advanced email filtering to block phishing links before they reach the inbox.
*   **Password Managers:** Encouraging the use of password managers, which will not auto-fill credentials on mismatched or deceptive domains.
