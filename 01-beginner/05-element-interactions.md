# 🟢 Module 05: Element Interactions

## Basic Interactions

### Click

```python
button = driver.find_element(By.ID, "submit")
button.click()
```

### Send Keys (Type)

```python
input_field = driver.find_element(By.ID, "username")
input_field.send_keys("john_doe")
```

### Clear

```python
input_field = driver.find_element(By.ID, "username")
input_field.clear()
```

### Get Text

```python
heading = driver.find_element(By.TAG_NAME, "h1")
text = heading.text
print(text)
```

### Get Attribute

```python
link = driver.find_element(By.TAG_NAME, "a")
href = link.get_attribute("href")
```

### Get CSS Value

```python
element = driver.find_element(By.ID, "myDiv")
color = element.value_of_css_property("color")
```

## Element Properties

| Property | ရှင်းလင်းချက် |
|----------|-------------|
| `text` | Visible text content |
| `tag_name` | HTML tag name |
| `size` | Element dimensions |
| `location` | Element position |
| `rect` | Bounding rectangle |

## Element State Checks

| Method | ရှင်းလင်းချက် |
|--------|-------------|
| `is_displayed()` | မြင်ရ/မမြင်ရ |
| `is_enabled()` | Enable/Disable |
| `is_selected()` | Selected/Not selected |

```python
checkbox = driver.find_element(By.ID, "agree")
print(checkbox.is_selected())   # False
checkbox.click()
print(checkbox.is_selected())   # True
```

## Form Interactions

### Text Input

```python
driver.find_element(By.NAME, "fname").send_keys("John")
driver.find_element(By.NAME, "lname").send_keys("Doe")
```

### Submit Form

```python
# Method 1: submit() ဖြင့်
driver.find_element(By.ID, "myForm").submit()

# Method 2: click submit button
driver.find_element(By.CSS_SELECTOR, "input[type='submit']").click()

# Method 3: press Enter
from selenium.webdriver.common.keys import Keys
driver.find_element(By.ID, "myInput").send_keys(Keys.RETURN)
```

### Keyboard Keys

```python
from selenium.webdriver.common.keys import Keys

element.send_keys(Keys.RETURN)      # Enter
element.send_keys(Keys.TAB)         # Tab
element.send_keys(Keys.ESCAPE)      # Escape
element.send_keys(Keys.BACKSPACE)   # Backspace
element.send_keys(Keys.DELETE)      # Delete
element.send_keys(Keys.ARROW_DOWN)  # Arrow down
element.send_keys(Keys.CONTROL, "a")  # Ctrl+A
element.send_keys(Keys.CONTROL, "c")  # Ctrl+C
element.send_keys(Keys.CONTROL, "v")  # Ctrl+V
```

## File Upload

```python
upload = driver.find_element(By.ID, "file-upload")
upload.send_keys("/path/to/file.txt")
```

## Information about Elements

```python
element = driver.find_element(By.ID, "myElement")

# Tag name
print(element.tag_name)           # "div"

# Text
print(element.text)               # "Hello World"

# Attributes
print(element.get_attribute("id"))    # "myElement"
print(element.get_attribute("class")) # "container"

# CSS
print(element.value_of_css_property("color"))  # "rgb(0, 0, 0)"

# Size & Location
print(element.size)               # {'height': 100, 'width': 200}
print(element.location)           # {'x': 50, 'y': 100}
print(element.rect)               # {'height': 100, 'width': 200, 'x': 50, 'y': 100}
```

## Alerts

```python
# Alert ကို accept ခြင်း
alert = driver.switch_to.alert
print(alert.text)          # Alert text ရယူခြင်း
alert.accept()             # OK click ခြင်း

# Alert ကို dismiss ခြင်း
alert.dismiss()            # Cancel click ခြင်း

# Alert ထဲ text ထည့်ခြင်း
alert.send_keys("input text")
```

## လက်တွေ့ ဥပမာ: Login Form

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

driver = webdriver.Chrome()
driver.get("https://example.com/login")

# Username ထည့်ခြင်း
driver.find_element(By.ID, "username").send_keys("admin")

# Password ထည့်ခြင်း
driver.find_element(By.ID, "password").send_keys("password123")

# Login button click ခြင်း
driver.find_element(By.CSS_SELECTOR, "button[type='submit']").click()

# Dashboard ရောက်ကြောင်း စစ်ဆေးခြင်း
assert "Dashboard" in driver.title

driver.quit()
```

---

**နောက် section:** [🟡 Intermediate →](../02-intermediate/01-waits.md)
