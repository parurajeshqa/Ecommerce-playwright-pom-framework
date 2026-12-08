🛒 Ecommerce Playwright POM Automation Framework
Overview
This project is an end-to-end test automation framework for an E-commerce application, developed using Playwright and the Page Object Model (POM) design pattern.

The framework is designed to automate critical e-commerce user journeys, improve test maintainability, support reusable components, and provide reliable test execution and reporting.

Tech Stack
Automation Tool: Playwright
Programming Language: JavaScript / TypeScript (update based on your implementation)
Design Pattern: Page Object Model (POM)
Test Runner: Playwright Test
Browser Coverage: Chromium, Firefox, WebKit
Reporting: Playwright HTML Report
Version Control: Git and GitHub
CI/CD: GitHub Actions
Project Features
Page Object Model (POM) architecture.
Reusable page classes and locators.
End-to-end test automation.
Cross-browser testing support.
Automatic waiting and assertions using Playwright.
Test execution through command-line interface.
HTML test reports.
Screenshot and video capture on test failures (when configured).
GitHub integration for version control.
GitHub Actions integration for continuous testing (when configured).
Project Structure

text
Ecommerce-playwright-pom-framework/
│
├── .github/
│   └── workflows/
│       └── playwright.yml
│
├── pages/
│   └── Page Object classes
│
├── tests/
│   └── Test specification files
│
├── test-results/
│
├── playwright-report/
│
├── playwright.config.js
├── package.json
├── package-lock.json
└── README.md
Note: Update the folder structure above to match your actual project.

Prerequisites
Make sure the following tools are installed:

Node.js
npm
Git
Visual Studio Code (recommended)
Installation
1. Clone the repository


bash
git clone https://github.com/parurajeshqa/Ecommerce-playwright-pom-framework.git
2. Navigate to the project directory


bash
cd Ecommerce-playwright-pom-framework
3. Install dependencies


bash
npm install
4. Install Playwright browsers


bash
npx playwright install
Running Tests
Run all tests


bash
npx playwright test
Run tests in headed mode


bash
npx playwright test --headed
Run tests in a specific browser


bash
npx playwright test --project=chromium
Run a specific test file


bash
npx playwright test tests/example.spec.js
Run tests in debug mode


bash
npx playwright test --debug
Test Reports
After test execution, generate and view the HTML report:


bash
npx playwright show-report
The HTML report provides information about:

Passed test cases.
Failed test cases.
Execution duration.
Error details.
Screenshots and traces (when configured).
Page Object Model (POM)
This framework follows the Page Object Model design pattern.

Each application page is represented by a separate page class containing:

Page locators.
Reusable page methods.
User interaction methods.
Page-specific functionality.
Test specifications interact with these page objects instead of directly duplicating locators and actions.

Benefits of POM:

Improved code reusability.
Better test maintenance.
Reduced code duplication.
Improved readability.
Easier scalability.
GitHub Repository
Source code:

https://github.com/parurajeshqa/Ecommerce-playwright-pom-framework

Future Enhancements
Integrate automated test execution with GitHub Actions.
Add cross-browser execution.
Implement data-driven testing.
Add environment-based configuration.
Integrate API testing.
Publish automated test execution reports.
Author
Parumohan

QA Automation Engineer | Playwright | JavaScript | Selenium | Test Automation

GitHub: https://github.com/parurajeshqa

If you find this project useful, feel free to explore the repository and provide feedback.

Happy Testing! 🚀
