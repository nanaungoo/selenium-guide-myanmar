# 🟡 Module 01: Waits

## Waits ဆိုတာဘာလဲ?

Web page တွင် elements များသည် dynamically load ဖြစ်တတ်ပါသည်။ Selenium တွင် **wait strategies** ၃ မျိုးဖြင့် element များကို စောင့်ဆိုင်းနိုင်ပါသည်။

## 1. Implicit Wait

Driver ကို element ရှာသည့်အခါ သတ်မှတ်ထားသော အချိန်အထိ စောင့်ဆိုင်းခိုင်းခြင်း —

```python
driver.implicitly_wait(10)  # 10 seconds

# ယခု element ရှာသည့်အခါ 10 seconds အထိ စောင့်ပေးပါမည်
element = driver.find_element(By.ID, "dynamicElement")
```

### Characteristics

| Feature | ရှင်းလင်းချက် |
|---------|-------------|
| Scope | Driver-wide (global) |
| Applies to | findElement/findElements |
| Default | 0 (no wait) |
| Once set | Applies to all subsequent calls |

## 2. Explicit Wait

Condition တစ်ခု ပြည့်မီသည်အထိ စောင့်ဆိုင်းခြင်း —

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.support import expected_conditions as EC

wait = WebDriverWait(driver, 10)

# Element clickable ဖြစ်သည်အထိ စောင့်ခြင်း
element = wait.until(
    EC.element_to_be_clickable((By.ID, "submit"))
)
element.click()
```

### Expected Conditions

| Condition | ရှင်းလင်းချက် |
|-----------|-------------|
| `presence_of_element_located` | DOM ထဲ element ရှိခြင်း |
| `visibility_of_element_located` | Element မြင်ရခြင်း |
| `element_to_be_clickable` | Element click လုပ်နိုင်ခြင်း |
| `text_to_be_present_in_element` | Element ထဲ text ပါခြင်း |
| `title_contains` | Title ထဲ text ပါခြင်း |
| `alert_is_present` | Alert ပေါ်လာခြင်း |
| `frame_to_be_available` | Frame ရှိခြင်း |
| `invisibility_of_element` | Element ပျောက်ခြင်း |
| `staleness_of` | Element stale ဖြစ်ခြင်း |

### ဥပမာများ

```python
wait = WebDriverWait(driver, 10)

# Element visible ဖြစ်သည်အထိ
element = wait.until(
    EC.visibility_of_element_located((By.ID, "loading"))
)

# Text ပေါ်လာသည်အထိ
wait.until(
    EC.text_to_be_present_in_element((By.ID, "status"), "Complete")
)

# Title ပြောင်းသည်အထိ
wait.until(EC.title_contains("Dashboard"))

# Alert ပေါ်လာသည်အထိ
alert = wait.until(EC.alert_is_present())
```

## 3. Fluent Wait

Custom wait strategy ဖြင့် polling frequency နှင့် exception handling သတ်မှတ်ခြင်း —

```python
from selenium.webdriver.support.ui import WebDriverWait
from selenium.common.exceptions import NoSuchElementException

wait = WebDriverWait(
    driver,
    timeout=10,
    poll_frequency=2,        # 2 seconds တိုင်း check ခြင်း
    ignored_exceptions=[NoSuchElementException]
)

element = wait.until(
    EC.presence_of_element_located((By.ID, "dynamic"))
)
```

## Implicit vs Explicit

| Feature | Implicit | Explicit |
|---------|----------|----------|
| Scope | Global | Per-element |
| Condition | Simple timeout | Custom condition |
| Performance | Slower | Faster |
| Recommendation | Avoid | Use this |

> 💡 **Recommendation:** Implicit wait ကို avoid လုပ်ပါ။ Explicit wait ကိုသာ အသုံးပြုပါ။

## Custom Expected Condition

```python
class element_has_css_class:
    def __init__(self, locator, css_class):
        self.locator = locator
        self.css_class = css_class

    def __call__(self, driver):
        element = driver.find_element(*self.locator)
        if self.css_class in element.get_attribute("class"):
            return element
        return False

# အသုံးပြုခြင်း
wait = WebDriverWait(driver, 10)
element = wait.until(
    element_has_css_class((By.ID, "myElement"), "active")
)
```

---

**နောက် module:** [Navigation & Windows →](02-navigation.md)
