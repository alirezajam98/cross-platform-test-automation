# Cross-Platform Test Automation Framework

> One test suite. Three platforms. Zero duplicated tests.

A production mobile test automation framework I designed and built end to end at **blu Bank** — running the same tests, unchanged, on **Android, iOS and PWA**.

**Stack:** Python · Appium 2 · pytest · Page Object Model · Allure · ReportPortal

---

## Why it exists

Most teams end up maintaining three separate suites — one per platform — and every feature change has to be written, reviewed and fixed three times. This framework removes that duplication: the test logic lives in **one place**, and only the element locators differ per platform.

## The core idea: `android-id` / `ios-id` / `pwa-id`

Every Page Object declares its locators for all three platforms **side by side**. At runtime, the framework resolves the locator for the selected platform, so the same test runs on any phone or platform without a single `if platform == ...` in the test itself.

```python
# Illustrative example (synthetic — not production code)
class LoginPage(BasePage):
    username_input = {
        "android-id": "com.example:id/username_input",
        "ios-id":     "username_input",
        "pwa-id":     "[data-testid='username-input']",
    }
    login_button = {
        "android-id": "com.example:id/login_button",
        "ios-id":     "login_button",
        "pwa-id":     "[data-testid='login-button']",
    }

    def login(self, username, password):
        self.type(self.username_input, username)   # resolved per platform
        self.type(self.password_input, password)
        self.tap(self.login_button)
```

```python
# The test never changes — it runs identically on Android, iOS and PWA
def test_successful_login(login_page, home_page):
    login_page.login("demo_user", "demo_password")
    assert home_page.is_welcome_visible()
```

## Architecture

```mermaid
flowchart TD
    T["Tests (pytest)<br/>written once, platform-agnostic"] --> PO["Page Objects (170)<br/>android-id / ios-id / pwa-id side by side"]
    PO --> R["Locator Resolver<br/>picks the selected platform's locator at runtime"]
    R --> D["Appium 2 drivers"]
    D --> A["Android devices"]
    D --> I["iOS devices"]
    D --> P["PWA (mobile web)"]
    A & I & P --> F["Parallel device farm<br/>+ light/dark theme matrix"]
    F --> REP["Allure + ReportPortal reporting"]
```

## By the numbers

| Metric | Value |
|---|---|
| Test cases | **357** |
| Page Objects | **170** |
| Product features covered | **52** |
| Platforms | Android · iOS · PWA (one shared architecture) |
| Execution | Parallel, multi-device farm |
| Theme matrix | Light / dark |
| Reporting | Allure + ReportPortal |

## Design principles

- **Tests describe behavior, not platforms.** Platform differences are data (locators), not branches in test code.
- **Page Objects own the UI.** Screens expose intent-level actions (`login()`, `transfer()`), never raw element hunting in tests.
- **Stable by construction.** Per-platform accessibility IDs keep locators resilient to layout and copy changes.
- **Parallel from day one.** The suite is built for a device farm, with theme (light/dark) as another matrix dimension.
- **Reports people actually read.** Allure for rich per-run detail, ReportPortal for trends and failure analysis over time.

## Built by

**Alireza Jamshidi** — QA Engineer at blu Bank, specializing in cross-platform mobile test automation.
[LinkedIn](https://linkedin.com/in/alireza-jamshidi-qa)

