# 🟡 Module 02: Navigation & Windows

## Navigation

### Basic Navigation

```python
driver.get("https://example.com")    # URL သို့ သွားခြင်း
driver.back()                         # နောက်သို့
driver.forward()                      # ရှေ့သို့
driver.refresh()                      # Refresh
```

### URL & Title

```python
print(driver.current_url)    # Current URL
print(driver.title)          # Page title
print(driver.page_source)    # HTML source
```

### Navigate Object

```python
nav = driver.navigate()
nav.to("https://example.com")
nav.back()
nav.forward()
nav.refresh()
```

## Windows

### Window Handles

```python
# Current window handle
main_window = driver.current_window_handle

# All window handles
all_windows = driver.window_handles
```

### Multiple Windows

```python
# New window ဖွင့်ခြင်း
driver.execute_script("window.open('https://example.com');")

# Window ပြောင်းခြင်း
for handle in driver.window_handles:
    if handle != main_window:
        driver.switch_to.window(handle)
        break

# ပြန်ပြောင်းခြင်း
driver.switch_to.window(main_window)
```

### New Window (Selenium 4)

```python
# New window/tab ဖွင့်ခြင်း
driver.switch_to.new_window('window')  # New window
driver.switch_to.new_window('tab')     # New tab
```

## Frames

### Switch to Frame

```python
# By name/id
driver.switch_to.frame("frameName")

# By index
driver.switch_to.frame(0)

# By element
frame_element = driver.find_element(By.ID, "myFrame")
driver.switch_to.frame(frame_element)
```

### Switch Back

```python
# Main content သို့ ပြန်ခြင်း
driver.switch_to.default_content()

# Parent frame သို့
driver.switch_to.parent_frame()
```

### Nested Frames

```python
driver.switch_to.frame("outer")
driver.switch_to.frame("inner")
# ... interact ...
driver.switch_to.parent_frame()  # outer သို့
driver.switch_to.default_content()  # main သို့
```

## Iframes

```python
# iframe ထဲသို့
iframe = driver.find_element(By.CSS_SELECTOR, "iframe#content")
driver.switch_to.frame(iframe)

# ပြန်ထွက်ခြင်း
driver.switch_to.default_content()
```

## Cookies

### Get Cookies

```python
# Cookie တစ်ခု
cookie = driver.get_cookie("session_id")
print(cookie)

# Cookies အားလုံး
cookies = driver.get_cookies()
for cookie in cookies:
    print(cookie['name'], cookie['value'])
```

### Add Cookie

```python
driver.add_cookie({
    "name": "session_id",
    "value": "abc123",
    "domain": ".example.com",
    "path": "/",
    "secure": True,
    "httpOnly": True
})
```

### Delete Cookie

```python
driver.delete_cookie("session_id")  # Cookie တစ်ခု
driver.delete_all_cookies()          # Cookies အားလုံး
```

## Alerts

```python
# Alert accept ခြင်း
alert = driver.switch_to.alert
alert.accept()

# Alert dismiss ခြင်း
alert.dismiss()

# Alert text ရယူခြင်း
text = alert.text

# Prompt ထဲ text ထည့်ခြင်း
alert.send_keys("input")
```

## Print Page

```python
# PDF အဖြစ် print ခြင်း
pdf = driver.print_page()
with open("page.pdf", "wb") as f:
    f.write(base64.b64decode(pdf))
```

---

**နောက် module:** [Actions API →](03-actions-api.md)
