# 🟡 Module 04: Select & Dropdowns

## Select Lists

HTML `<select>` element ကို စီမံခြင်းအတွက် Selenium တွင် `Select` class ပါဝင်ပါသည်။

```python
from selenium.webdriver.support.ui import Select
```

### Select by Value

```python
dropdown = Select(driver.find_element(By.ID, "country"))
dropdown.select_by_value("mm")  # value="mm"
```

### Select by Visible Text

```python
dropdown.select_by_visible_text("Myanmar")
```

### Select by Index

```python
dropdown.select_by_index(3)  # 0-based index
```

### Get Selected Option

```python
selected = dropdown.first_selected_option
print(selected.text)
print(selected.get_attribute("value"))
```

### Get All Options

```python
options = dropdown.options
for option in options:
    print(option.text)
```

### Deselect (Multi-select)

```python
multi_select = Select(driver.find_element(By.ID, "languages"))
multi_select.deselect_by_value("en")
multi_select.deselect_by_visible_text("English")
multi_select.deselect_by_index(0)
multi_select.deselect_all()
```

### Check Multi-select

```python
print(dropdown.is_multiple)  # True/False
```

## Checkboxes

```python
checkbox = driver.find_element(By.ID, "agree")

# Check
if not checkbox.is_selected():
    checkbox.click()

# Uncheck
if checkbox.is_selected():
    checkbox.click()
```

## Radio Buttons

```python
radio = driver.find_element(By.CSS_SELECTOR, "input[value='male']")
radio.click()

# ရွေးချယ်ထားခြင်း ရှိ/မရှိ
print(radio.is_selected())  # True
```

## လက်တွေ့ ဥပမာ: Registration Form

```python
from selenium import webdriver
from selenium.webdriver.common.by import By
from selenium.webdriver.support.ui import Select
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

driver = webdriver.Chrome()
driver.get("https://example.com/register")

wait = WebDriverWait(driver, 10)

# Text inputs
driver.find_element(By.NAME, "fname").send_keys("John")
driver.find_element(By.NAME, "lname").send_keys("Doe")
driver.find_element(By.NAME, "email").send_keys("john@example.com")

# Select dropdown
country = Select(driver.find_element(By.ID, "country"))
country.select_by_visible_text("Myanmar")

# Checkbox
agree = driver.find_element(By.ID, "agree")
if not agree.is_selected():
    agree.click()

# Radio button
driver.find_element(By.CSS_SELECTOR, "input[value='male']").click()

# Submit
driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

# Wait for success
wait.until(EC.url_contains("success"))

driver.quit()
```

---

**နောက် module:** [Support Features →](05-support-features.md)
