# 🟢 Module 04: Locator Strategies

## Locators ဆိုတာဘာလဲ?

**Locator** သည် web page ပေါ်ရှိ element တစ်ခုကို ရှာဖွေရန် အသုံးပြုပါသည်။ Selenium တွင် locator strategies ၈ မျိုး ပါဝင်ပါသည်။

## 8 Locator Strategies

### 1. ID (Recommended)

Element ၏ `id` attribute ဖြင့် ရှာခြင်း —

```python
element = driver.find_element(By.ID, "username")
```

```html
<input id="username" type="text">
```

### 2. Name

Element ၏ `name` attribute ဖြင့် ရှာခြင်း —

```python
element = driver.find_element(By.NAME, "email")
```

```html
<input name="email" type="text">
```

### 3. Class Name

Element ၏ `class` attribute ဖြင့် ရှာခြင်း —

```python
element = driver.find_element(By.CLASS_NAME, "information")
```

```html
<input class="information" type="text">
```

### 4. Tag Name

HTML tag name ဖြင့် ရှာခြင်း —

```python
elements = driver.find_elements(By.TAG_NAME, "input")
```

### 5. Link Text

`<a>` tag ၏ exact visible text ဖြင့် ရှာခြင်း —

```python
element = driver.find_element(By.LINK_TEXT, "Selenium Official Page")
```

```html
<a href="selenium.dev">Selenium Official Page</a>
```

### 6. Partial Link Text

`<a>` tag ၏ text အချို့ဖြင့် ရှာခြင်း —

```python
element = driver.find_element(By.PARTIAL_LINK_TEXT, "Selenium")
```

### 7. CSS Selector

CSS selector ဖြင့် ရှာခြင်း —

```python
# ID selector
element = driver.find_element(By.CSS_SELECTOR, "#username")

# Class selector
element = driver.find_element(By.CSS_SELECTOR, ".information")

# Attribute selector
element = driver.find_element(By.CSS_SELECTOR, "input[name='email']")

# Compound selector
element = driver.find_element(By.CSS_SELECTOR, "form input.information")

# Child selector
element = driver.find_element(By.CSS_SELECTOR, "div > input")

# nth-child
element = driver.find_element(By.CSS_SELECTOR, "li:nth-child(2)")
```

### 8. XPath

XPath expression ဖြင့် ရှာခြင်း —

```python
# Absolute XPath
element = driver.find_element(By.XPATH, "/html/body/form/input")

# Relative XPath
element = driver.find_element(By.XPATH, "//input[@id='username']")

# Contains
element = driver.find_element(By.XPATH, "//input[contains(@class, 'info')]")

# Text
element = driver.find_element(By.XPATH, "//a[text()='Selenium Official Page']")

# Contains text
element = driver.find_element(By.XPATH, "//a[contains(text(), 'Selenium')]")

# OR
element = driver.find_element(By.XPATH, "//input[@id='username' or @name='user']")

# Parent
element = driver.find_element(By.XPATH, "//input[@id='username']/parent::form")
```

## Locator Priority

| Priority | Locator | Reason |
|----------|---------|--------|
| 1 | **ID** | Unique, fastest |
| 2 | **Name** | Often unique for forms |
| 3 | **CSS Selector** | Fast, readable |
| 4 | **XPath** | Flexible, powerful |
| 5 | **Class Name** | May match multiple |
| 6 | **Tag Name** | Usually too broad |
| 7 | **Link Text** | Links only |
| 8 | **Partial Link Text** | Links only |

## Finding Multiple Elements

```python
# Elements အားလုံးရယူခြင်း
inputs = driver.find_elements(By.TAG_NAME, "input")

for input_element in inputs:
    print(input_element.get_attribute("type"))
```

## Relative Locators (Selenium 4)

အခြား element များနှင့် နှိုင်းယှဉ်ပြီး element ရှာခြင်း —

```python
from selenium.webdriver.common.relative_locator import locate_with

# "password" field ၏ အောက်ရှိ element
element = driver.find_element(
    locate_with(By.TAG_NAME, "input").below(By.ID, "password"))
```

| Method | ရှင်းလင်းချက် |
|--------|-------------|
| `above()` | အထက်တွင် ရှိသော |
| `below()` | အောက်တွင် ရှိသော |
| `to_left_of()` | ဘယ်ဘက်တွင် ရှိသော |
| `to_right_of()` | ညာဘက်တွင် ရှိသော |
| `near()` | အနီးတွင် ရှိသော |

## XPath vs CSS Selector

| Feature | XPath | CSS Selector |
|---------|-------|-------------|
| Direction | Both (up/down) | Down only |
| Text search | ✅ | ❌ |
| Parent selection | ✅ | ❌ |
| Performance | Slower | Faster |
| Readability | Complex | Simpler |
| axes | ✅ (parent, sibling) | ❌ |

---

**နောက် module:** [Element Interactions →](05-element-interactions.md)
