# 🟡 Module 05: Support Features

## Support Classes

Selenium တွင် higher-level features များပေးသော support classes များ ပါဝင်ပါသည်။

## Expected Conditions

```python
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.support.ui import WebDriverWait

wait = WebDriverWait(driver, 10)
```

### Common Conditions

```python
# Element present in DOM
element = wait.until(
    EC.presence_of_element_located((By.ID, "myId"))
)

# Element visible
element = wait.until(
    EC.visibility_of_element_located((By.ID, "myId"))
)

# Element clickable
element = wait.until(
    EC.element_to_be_clickable((By.ID, "submit"))
)

# All elements visible
elements = wait.until(
    EC.visibility_of_all_elements_located((By.CLASS_NAME, "item"))
)

# Text present
wait.until(
    EC.text_to_be_present_in_element((By.ID, "status"), "Done")
)

# Title contains
wait.until(EC.title_contains("Dashboard"))

# URL contains
wait.until(EC.url_contains("/dashboard"))

# Alert present
alert = wait.until(EC.alert_is_present())

# Frame available
wait.until(EC.frame_to_be_available_and_switch_to_it("frameName"))

# Element invisible (loading complete)
wait.until(
    EC.invisibility_of_element_located((By.ID, "loading"))
)

# Staleness (element removed from DOM)
old_element = driver.find_element(By.ID, "old")
wait.until(EC.staleness_of(old_element))
```

## Select Lists (Support)

```python
from selenium.webdriver.support.ui import Select

select = Select(driver.find_element(By.ID, "dropdown"))
select.select_by_value("value")
select.select_by_visible_text("Text")
select.select_by_index(0)
```

## Listeners

WebDriver listener ဖြင့် events များကို listen လုပ်နိုင်ပါသည် —

```python
from selenium.webdriver.support.events import EventFiringWebDriver, AbstractEventListener

class MyListener(AbstractEventListener):
    def before_navigate_to(self, url, driver):
        print(f"Navigating to: {url}")
    
    def after_navigate_to(self, url, driver):
        print(f"Loaded: {url}")
    
    def before_click(self, element, driver):
        print(f"Clicking: {element.tag_name}")
    
    def on_exception(self, exception, driver):
        print(f"Exception: {exception}")

# Usage
driver = EventFiringWebDriver(webdriver.Chrome(), MyListener())
```

## Colors

```python
from selenium.webdriver.support.color import Color

# Parse color
color = Color.from_string("#ff0000")
print(color.hex)       # #ff0000
print(color.rgb)       # rgb(255, 0, 0)
print(color.rgba)      # rgba(255, 0, 0, 1)

# From CSS value
color = Color.from_string("rgb(255, 0, 0)")
print(color.hex)       # #ff0000
```

## ThreadGuard

Multi-threaded environment တွင် driver access ကို protect လုပ်ပေးပါသည် —

```python
from selenium.webdriver.support.thread_guard import ThreadGuard

driver = ThreadGuard.ensure_thread_safety(webdriver.Chrome())
```

---

**နောက် section:** [🔴 Advanced →](../03-advanced/01-selenium-grid.md)
