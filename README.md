# Automation_Project
# Demo Web Shop Registration Automation

## 📌 Project Overview
This project is a simple Selenium WebDriver automation script that registers a new user on the [Demo Web Shop](https://demowebshop.tricentis.com/) website.

It uses **Java** and **Selenium** to automate the browser actions for:
- Navigating to the website
- Clicking on the **Register** link
- Filling out the registration form
- Submitting the form
- Validating the test case status

---

## 🛠 Technologies Used
- **Java** (JDK 8+)
- **Selenium WebDriver**
- **Google Chrome**
- **ChromeDriver**

---

## 📂 Project Structure
Pratices/
│
├── Register_To_DemoShop.java # Main automation script
├── README.md # Project documentation
└── drivers/
└── chromedriver.exe # ChromeDriver executable

markdown
Copy
Edit

---

## ⚙️ How to Run
1. **Install Java** (JDK 8 or higher) and set up `JAVA_HOME`.
2. **Install Google Chrome** browser.
3. **Download ChromeDriver** matching your Chrome version:
   - https://chromedriver.chromium.org/downloads
4. Place `chromedriver.exe` in the `drivers` folder.
5. Clone this repository:
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
6.Open the project in your IDE (Eclipse, IntelliJ, VS Code with Java plugin).

7.Run the Register_To_DemoShop.java file.
**🖥 Expected Output**
Opens Chrome browser

Navigates to Demo Web Shop

Registers a new account with the provided details

Prints "Test case is pass" if successful, otherwise "Test case is fail"



