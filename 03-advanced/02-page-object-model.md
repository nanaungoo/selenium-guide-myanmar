# 🔴 Module 02: Page Object Model (POM)

## POM ဆိုတာဘာလဲ?

**Page Object Model** သည် test code ကို organize လုပ်သော design pattern ဖြစ်ပါသည်။ Page တစ်ခုချင်းစီအတွက် class ဖန်တီးပြီး page interactions များကို encapsulate လုပ်ပါသည်။

## Page Class

```python
# pages/login_page.py
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class LoginPage:
    # Locators
    USERNAME = (By.ID, "username")
    PASSWORD = (By.ID, "password")
    SUBMIT = (By.CSS_SELECTOR, "button[type='submit']")
    ERROR_MSG = (By.CLASS_NAME, "error-message")
    
    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 10)
    
    def goto(self):
        self.driver.get("https://example.com/login")
        return self
    
    def enter_username(self, username):
        self.wait.until(EC.visibility_of_element_located(self.USERNAME))
        self.driver.find_element(*self.USERNAME).send_keys(username)
        return self
    
    def enter_password(self, password):
        self.driver.find_element(*self.PASSWORD).send_keys(password)
        return self
    
    def click_submit(self):
        self.driver.find_element(*self.SUBMIT).click()
        return self
    
    def login(self, username, password):
        self.goto()
        self.enter_username(username)
        self.enter_password(password)
        self.click_submit()
        return self
    
    def get_error_message(self):
        return self.driver.find_element(*self.ERROR_MSG).text
```

## Test ထဲတွင် POM အသုံးပြုခြင်း

```python
import pytest
from pages.login_page import LoginPage

class TestLogin:
    def test_successful_login(self, driver):
        login_page = LoginPage(driver)
        login_page.login("admin", "password123")
        
        assert "Dashboard" in driver.title
    
    def test_invalid_login(self, driver):
        login_page = LoginPage(driver)
        login_page.login("wrong", "wrong")
        
        error = login_page.get_error_message()
        assert "Invalid credentials" in error
```

## Multiple Pages

```python
# pages/home_page.py
class HomePage:
    SEARCH_BOX = (By.NAME, "q")
    SEARCH_BTN = (By.ID, "search-btn")
    
    def __init__(self, driver):
        self.driver = driver
    
    def search(self, query):
        self.driver.find_element(*self.SEARCH_BOX).send_keys(query)
        self.driver.find_element(*self.SEARCH_BTN).click()
        return SearchResultsPage(self.driver)

# pages/search_results_page.py
class SearchResultsPage:
    RESULTS = (By.CLASS_NAME, "result-item")
    
    def __init__(self, driver):
        self.driver = driver
    
    def get_results(self):
        return self.driver.find_elements(*self.RESULTS)
```

## Fluent API

```python
# Method chaining ဖြင့်
LoginPage(driver) \
    .goto() \
    .enter_username("admin") \
    .enter_password("password") \
    .click_submit()
```

## Base Page

```python
# pages/base_page.py
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

class BasePage:
    def __init__(self, driver):
        self.driver = driver
        self.wait = WebDriverWait(driver, 10)
    
    def find(self, locator):
        return self.driver.find_element(*locator)
    
    def find_all(self, locator):
        return self.driver.find_elements(*locator)
    
    def click(self, locator):
        self.wait.until(EC.element_to_be_clickable(locator))
        self.find(locator).click()
    
    def type(self, locator, text):
        self.wait.until(EC.visibility_of_element_located(locator))
        self.find(locator).send_keys(text)
    
    def get_text(self, locator):
        return self.find(locator).text
    
    def is_visible(self, locator):
        try:
            return self.find(locator).is_displayed()
        except:
            return False

# pages/login_page.py
class LoginPage(BasePage):
    USERNAME = (By.ID, "username")
    PASSWORD = (By.ID, "password")
    SUBMIT = (By.CSS_SELECTOR, "button[type='submit']")
    
    def login(self, username, password):
        self.goto()
        self.type(self.USERNAME, username)
        self.type(self.PASSWORD, password)
        self.click(self.SUBMIT)
```

## Best Practices

| Practice | ရှင်းလင်းချက် |
|----------|-------------|
| **Separate locators** | Locators ကို class variables အဖြစ် ထားပါ |
| **Encapsulate actions** | Complex actions ကို method အဖြစ် ရေးပါ |
| **Return page objects** | Navigation methods မှ page object return ပါ |
| **Wait in page objects** | Wait logic ကို page class ထဲတွင် ထားပါ |
| **Fluent interface** | Method chaining support လုပ်ပါ |

---

**နောက် module:** [Browser Configuration →](03-browsers-config.md)
