# nopCommerce Selenium and Cucumber Automation

A Java web UI automation project for the [nopCommerce demo store](https://demo.nopcommerce.com/). It combines Selenium WebDriver page objects with Cucumber feature files and TestNG's Cucumber runner.

## Coverage

The feature files under `src/main/resources/Features` describe scenarios for:

- User registration
- User login
- Changing the displayed currency to Euro
- Product search by name and SKU
- Navigating product categories
- Home page product sliders
- Opening social and other follow-us links
- Adding products to the wishlist and checking wishlist contents

The scenarios are tagged `@smoke`. Search scenarios use example tables to test multiple product names and SKUs.

## Technology stack

Dependencies declared in `pom.xml`:

- Java
- Selenium Java 3.141.59
- Cucumber Java 7.9.0
- Cucumber TestNG 7.3.4
- WebDriverManager 5.1.0
- JavaFaker 1.0.2
- Maven

The browser setup in `StepDefinBase` starts Firefox using WebDriverManager and opens the nopCommerce demo store.

## Project structure

```text
.
├── pom.xml
└── src/
    ├── main/
    │   ├── java/pages/                 # Page objects and shared Selenium actions
    │   └── resources/Features/         # Cucumber feature files
    └── test/java/
        ├── TestRunner/                 # Cucumber TestNG runner
        ├── data/                       # Test data
        └── stepDefin/                  # Cucumber step definitions and hooks
```

## Prerequisites

- JDK and Maven
- Firefox browser
- Internet access to the nopCommerce demo store

WebDriverManager is used to set up GeckoDriver for Firefox. The browser and driver versions must be compatible.

## Setup

Clone the repository and change to its directory:

```bash
git clone https://github.com/AbdelrahmanAkl/NopCommerceSeleniumCucumber-FWD-.git
cd NopCommerceSeleniumCucumber-FWD-
```

Download dependencies and compile the project with Maven:

```bash
mvn test
```

## Runner configuration

Before running the Cucumber scenarios, update `src/test/java/TestRunner/runner.java` to use paths and packages in this repository. The checked-in runner currently points to a feature directory on a local Windows machine and a glue package that is not present here. The repository's feature directory is:

```text
src/main/resources/Features
```

The step definitions and hooks are in:

```text
stepDefin
```

The runner is configured to select the `@smoke` tag and write Cucumber reports to `target/cucumber.html`, `target/cucumber.json`, `target/cukes.xml`, and `target/rerun.txt`. Ensure the runner is included in your IDE or Maven test configuration; its class name is `runner`, which may not be picked up by Maven Surefire's default test class patterns.

## Test data

Review the test data in `src/test/java/data` and the feature files before running scenarios against shared systems. Use only authorized test accounts and avoid committing real credentials or personal information.

## Notes

- The project uses older Selenium and Cucumber dependency versions; keep the browser setup aligned with those dependencies.
- The repository includes Windows driver executables in `src/main/resources`, while the current hook uses WebDriverManager with Firefox. The hook does not use the checked-in drivers.
- The current runner configuration needs correction before it can reliably discover the repository's features and step definitions.
