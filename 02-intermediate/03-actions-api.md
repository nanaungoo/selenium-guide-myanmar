# 🟡 Module 03: Actions API

## Actions API ဆိုတာဘာလဲ?

**Actions API** သည် low-level input device simulation ပြုလုပ်ပေးပါသည်။ Keyboard, Mouse, Pen, Scroll Wheel များကို simulate လုပ်နိုင်ပါသည်။

## Keyboard Actions

### Key Down / Key Up

```python
from selenium.webdriver.common.action_chains import ActionChains
from selenium.webdriver.common.keys import Keys

actions = ActionChains(driver)

# Key နှိပ်ခြင်း
actions.key_down(Keys.SHIFT)
actions.send_keys("hello")  # HELLO
actions.key_up(Keys.SHIFT)
actions.perform()
```

### Send Keys to Element

```python
element = driver.find_element(By.ID, "input")
ActionChains(driver) \
    .send_keys_to_element(element, "text") \
    .perform()
```

### Key Combinations

```python
# Ctrl+A (Select All)
ActionChains(driver) \
    .key_down(Keys.CONTROL) \
    .send_keys("a") \
    .key_up(Keys.CONTROL) \
    .perform()

# Ctrl+C (Copy)
ActionChains(driver) \
    .key_down(Keys.CONTROL) \
    .send_keys("c") \
    .key_up(Keys.CONTROL) \
    .perform()
```

## Mouse Actions

### Click

```python
element = driver.find_element(By.ID, "button")

# Single click
ActionChains(driver).click(element).perform()

# Double click
ActionChains(driver).double_click(element).perform()

# Right click (context click)
ActionChains(driver).context_click(element).perform()
```

### Click and Hold

```python
element = driver.find_element(By.ID, "draggable")

ActionChains(driver) \
    .click_and_hold(element) \
    .perform()
```

### Move to Element

```python
element = driver.find_element(By.ID, "menu")

# Element ပေါ်သို့ mouse move ခြင်း
ActionChains(driver) \
    .move_to_element(element) \
    .perform()
```

### Move by Offset

```python
# Current position မှ offset ဖြင့် move ခြင်း
ActionChains(driver) \
    .move_by_offset(100, 200) \
    .perform()

# Element ၏ offset ဖြင့် move ခြင်း
element = driver.find_element(By.ID, "target")
ActionChains(driver) \
    .move_to_element_with_offset(element, 10, 20) \
    .perform()
```

### Drag and Drop

```python
source = driver.find_element(By.ID, "draggable")
target = driver.find_element(By.ID, "droppable")

# Method 1
ActionChains(driver) \
    .drag_and_drop(source, target) \
    .perform()

# Method 2: By offset
ActionChains(driver) \
    .drag_and_drop_by_offset(source, 100, 200) \
    .perform()
```

## Scroll Wheel Actions (Selenium 4.2+)

### Scroll Down

```python
from selenium.webdriver.common.action_chains import ActionChains

# By pixels
ActionChains(driver) \
    .scroll_by_amount(0, 500) \
    .perform()
```

### Scroll to Element

```python
element = driver.find_element(By.ID, "footer")

ActionChains(driver) \
    .scroll_to_element(element) \
    .perform()
```

### Scroll from Element

```python
element = driver.find_element(By.ID, "scrollable")

ActionChains(driver) \
    .scroll_from_origin(
        element,  # origin element
        0,        # delta_x
        500       # delta_y
    ) \
    .perform()
```

## Pen Actions (Selenium 4.2+)

```python
from selenium.webdriver.common.actions.pointer_input import PointerInput
from selenium.webdriver.common.actions.interaction import POINTER_PEN

pen = PointerInput(POINTER_PEN, "pen")
actions = ActionChains(driver, mouse=pen)

element = driver.find_element(By.ID, "canvas")
actions.move_to_element(element).click().perform()
```

## Chaining Actions

```python
ActionChains(driver) \
    .move_to_element(menu) \
    .pause(1) \
    .click(submenu) \
    .pause(0.5) \
    .send_keys("text") \
    .perform()
```

## Release All Actions

```python
# နှိပ်ထားသော keys/buttons အားလုံး release ခြင်း
driver.reset_input_state()
```

---

**နောက် module:** [Select & Dropdowns →](04-select-dropdowns.md)
