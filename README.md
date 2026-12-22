# Java Cucumber Hybrid Automation Framework

An enterprise-style Hybrid Test Automation Framework built using **Java, Selenium WebDriver, Cucumber BDD, TestNG and Maven**. The framework is designed to support scalable, maintainable and reusable UI automation with API testing, data-driven execution, reporting and CI/CD integration.

## Project Overview

This project demonstrates the design and development of a Hybrid Automation Framework by combining multiple automation approaches and industry-standard design patterns.

The framework aims to provide:
- Behaviour-Driven Development (BDD) using Cucumber.
- Selenium WebDriver-based UI automation.
- Page Object Model (POM) with PageFactory.
- TestNG integration for test execution and assertions.
- Data-driven testing using Scenario Outline and external test data.
- Reusable utilities and common automation components.
- API testing using REST Assured.
- Database validation using SQL.
- Centralized configuration and logging.
- Detailed test reporting using Allure.
- Parallel execution and CI/CD integration.

## Technology Stack

| Technology | Purpose |
|---|---|
| Java 21 | Programming language |
| Selenium WebDriver | Browser automation |
| Cucumber BDD | Behaviour-driven testing |
| TestNG | Test execution and assertions |
| Maven | Build and dependency management |
| Page Object Model | Framework design pattern |
| PageFactory | Web element initialization |
| REST Assured | API automation |
| Jackson | JSON processing |
| Log4j2 | Logging |
| Allure Reports | Test reporting |
| MySQL | Database validation |
| Git & GitHub | Version control |
| GitHub Actions | CI/CD automation |

## Framework Architecture

```text
Java-Cucumber-Hybrid-Framework/
│
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/gaurav/framework/
│   │   │       ├── config/
│   │   │       ├── constants/
│   │   │       ├── driver/
│   │   │       ├── pages/
│   │   │       ├── utils/
│   │   │       ├── api/
│   │   │       ├── database/
│   │   │       └── exceptions/
│   │   │
│   │   └── resources/
│   │       ├── config.properties
│   │       ├── log4j2.xml
│   │       └── testdata/
│   │
│   └── test/
│       ├── java/
│       │   └── com/gaurav/framework/
│       │       ├── runners/
│       │       ├── stepdefinitions/
│       │       ├── hooks/
│       │       ├── base/
│       │       └── dataproviders/
│       │
│       └── resources/
│           └── features/
│               ├── login.feature
│               ├── products.feature
│               └── checkout.feature
│
├── reports/
├── screenshots/
├── logs/
├── pom.xml
├── testng.xml
├── .gitignore
└── README.md
```

## Application Under Test

**Website:** https://www.saucedemo.com/

SauceDemo (Swag Labs) will be used as the primary application for implementing and validating UI automation scenarios.

### Planned Test Scenarios

**1. Login Module**
- Verify login with valid credentials.
- Verify login with invalid credentials.
- Verify login with empty credentials.
- Validate error messages.
- Execute data-driven login scenarios.

**2. Products Module**
- Verify product listing.
- Validate product information.
- Verify product sorting.
- Add products to the shopping cart.

**3. Shopping Cart Module**
- Verify added products.
- Remove products from the cart.
- Validate cart item count.
- Verify cart navigation.

**4. Checkout Module**
- Complete checkout workflow.
- Validate customer information.
- Verify order summary.
- Validate successful order completion.

## Framework Capabilities

The following capabilities are planned for implementation:

- [ ] Maven project setup and dependency management.
- [ ] Selenium WebDriver configuration.
- [ ] Multi-browser support.
- [ ] Cucumber BDD integration.
- [ ] TestNG runner integration.
- [ ] Feature files and step definitions.
- [ ] Hooks for setup and teardown.
- [ ] Page Object Model implementation.
- [ ] PageFactory integration.
- [ ] Reusable waits and browser utilities.
- [ ] Configuration management.
- [ ] Data-driven testing.
- [ ] Screenshot capture on failure.
- [ ] Logging using Log4j2.
- [ ] Allure reporting.
- [ ] REST Assured API automation.
- [ ] Database validation using SQL.
- [ ] Parallel test execution.
- [ ] ThreadLocal WebDriver management.
- [ ] GitHub Actions CI/CD integration.

## Prerequisites

Before running the framework, ensure the following are installed:

- Java Development Kit (JDK) 21.
- Apache Maven.
- IntelliJ IDEA or Eclipse.
- Google Chrome or another supported browser.
- Git.

Verify your environment:

```bash
java -version
mvn -version
git --version
```

## Installation and Execution

Clone the repository:

```bash
git clone https://github.com/GauravBhardwaj4/Java-Cucumber-Hybrid-Framework.git
```

Navigate to the project directory:

```bash
cd Java-Cucumber-Hybrid-Framework
```

Install dependencies and compile:

```bash
mvn clean install
```

Execute automated tests:

```bash
mvn test
```

*Execution commands will be finalized as the framework implementation progresses.*

## Project Development Roadmap

| Phase | Implementation | Status |
|---|---|---|
| 1 | Maven project setup and dependencies | Planned |
| 2 | WebDriver management | Planned |
| 3 | Cucumber and TestNG integration | Planned |
| 4 | Page Object Model implementation | Planned |
| 5 | Data-driven testing | Planned |
| 6 | API automation integration | Planned |
| 7 | Logging and reporting | Planned |
| 8 | Parallel execution | Planned |
| 9 | CI/CD integration | Planned |
| 10 | Framework optimization | Planned |

## Design Principles

The framework will follow these engineering principles:

- Reusability – Avoid duplicate automation code.
- Maintainability – Keep test logic separate from page interactions.
- Scalability – Support additional modules and test scenarios.
- Readability – Use meaningful Gherkin scenarios.
- Reliability – Implement explicit waits and robust synchronization.
- Modularity – Keep framework components independently maintainable.
- Extensibility – Support future UI, API and database automation.

## Author

**Gaurav Bhardwaj**

QA Automation Engineer | Java | Selenium | TestNG | Cucumber | API Testing

GitHub: https://github.com/GauravBhardwaj4

LinkedIn: https://www.linkedin.com/in/gauravbhardwaj4/

---

*This project is being developed incrementally as a practical demonstration of enterprise-level automation framework design and quality engineering practices.*