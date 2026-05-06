# 🔴 Module 05: Best Practices & Test Patterns

## Selenium မှ Recommend လုပ်သော အချက်များ

## Encouraged Practices

### 1. Page Object Model

Page တစ်ခုချင်းစီအတွက် class ဖန်တီးပြီး interactions များကို encapsulate လုပ်ပါ —

```python
class LoginPage:
    def __init__(self, driver):
        self.driver = driver
    
    def login(self, username, password):
        self.driver.find_element(By.ID, "username").send_keys(username)
        self.driver.find_element(By.ID, "password").send_keys(password)
        self.driver.find_element(By.ID, "submit").click()
```

### 2. Domain Specific Language (DSL)

Test-friendly methods များဖန်တီးပါ —

```python
# Instead of:
driver.find_element(By.ID, "email").send_keys("user@example.com")
driver.find_element(By.ID, "password").send_keys("secret")
driver.find_element(By.ID, "login-btn").click()

# Use:
login_page.login_as("user@example.com", "secret")
```

### 3. Generate Application State via API

Browser ဖြင့် state setup လုပ်ခြင်းထက် API ဖြင့် setup လုပ်ပါ —

```python
# ❌ Slow: Browser ဖြင့် registration
driver.get("/register")
driver.find_element(By.NAME, "username").send_keys("testuser")
# ... fill form, submit

# ✅ Fast: API ဖြင့်
requests.post("/api/register", json={"username": "testuser", "password": "pass"})
```

### 4. Mock External Services

External services များကို mock လုပ်ပါ —

```python
# Network interception
driver.execute_cdp_cmd('Network.setBlockedURLs', {
    'urls': ['https://analytics.example.com/*']
})
```

### 5. Improved Reporting

Screenshots, logs, videos များထည့်ပါ —

```python
@pytest.hookimpl(tryfirst=True, hookwrapper=True)
def pytest_runtest_makereport(item, call):
    outcome = yield
    rep = outcome.get_result()
    if rep.when == "call" and rep.failed:
        driver.save_screenshot(f"screenshots/{item.name}.png")
```

### 6. Avoid Sharing State

Test တစ်ခုချင်းစီကို independent ဖြစ်အောင်လုပ်ပါ —

```python
@pytest.fixture
def driver():
    d = webdriver.Chrome()
    yield d
    d.quit()  # Fresh browser per test
```

### 7. Use Good Locators

```python
# ✅ Good: ID, data-testid
driver.find_element(By.ID, "submit-btn")
driver.find_element(By.CSS_SELECTOR, "[data-testid='login']")

# ❌ Bad: Fragile CSS/XPath
driver.find_element(By.CSS_SELECTOR, "div > div > span:nth-child(3)")
```

### 8. Test Independence

Test များကို တစ်ခုနှင့်တစ်ခု မှီခိုမှုမရှိအောင် ရေးပါ —

```python
# ❌ Bad: Test 2 depends on Test 1
def test_create_user(driver):
    # Create user
    ...

def test_login_user(driver):
    # Assumes user exists from test 1
    ...

# ✅ Good: Each test is independent
def test_create_user(driver):
    setup_user_via_api()
    # ...

def test_login_user(driver):
    setup_user_via_api()  # Self-contained
    # ...
```

### 9. Fresh Browser per Test

```python
@pytest.fixture
def driver():
    d = webdriver.Chrome()
    d.implicitly_wait(10)
    yield d
    d.quit()
```

## Discouraged Practices

| Practice | ရှင်းလင်းချက် |
|----------|-------------|
| **Captchas** | Captcha solving automate မလုပ်ပါနှင့် |
| **File downloads** | Browser download ကို test မလုပ်ပါနှင့် |
| **HTTP response codes** | UI test ထဲတွင် status code မစစ်ပါနှင့် |
| **Gmail/Email** | Real email service ကို test မလုပ်ပါနှင့် |
| **Test dependency** | Test များကို dependent မဖြစ်စေပါနှင့် |
| **Performance testing** | Selenium ကို performance test မလုပ်ပါနှင့် |
| **Link spidering** | Selenium ကို link crawler အဖြစ် မသုံးပါနှင့် |
| **2FA** | Two-factor auth ကို automate မလုပ်ပါနှင့် |

## CI/CD Integration

### pytest.ini

```ini
[pytest]
addopts = --html=report.html --self-contained-html
testpaths = tests
```

### GitHub Actions

```yaml
name: Selenium Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-python@v5
        with:
          python-version: '3.12'
      - run: pip install selenium pytest
      - run: pytest tests/
```

## Test Structure

```
tests/
├── conftest.py          # Fixtures
├── pages/               # Page objects
│   ├── base_page.py
│   ├── login_page.py
│   └── dashboard_page.py
├── tests/               # Test files
│   ├── test_login.py
│   └── test_dashboard.py
└── utilities/           # Helpers
    ├── api_helper.py
    └── data_helper.py
```

---

**ပြီးပါပြီ! 🎉** Selenium learning path အားလုံးကို ပြီးမြောက်ပါပြီ။

[← ပြန်သွားရန်](../README.md)
