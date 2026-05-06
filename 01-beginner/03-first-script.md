# 🟢 Module 03: ပထမဆုံး Script ရေးခြင်း

## Basic Script Structure

```python
from selenium import webdriver
from selenium.webdriver.common.by import By

# 1. Driver ဖန်တီးခြင်း
driver = webdriver.Chrome()

# 2. URL သို့ navigate ခြင်း
driver.get("https://www.selenium.dev")

# 3. Element ရှာဖွေခြင်း
element = driver.find_element(By.TAG_NAME, "h1")

# 4. Text ရယူခြင်း
print(element.text)

# 5. Browser ပိတ်ခြင်း
driver.quit()
```

## Java Version

```java
import org.openqa.selenium.WebDriver;
import org.openqa.selenium.chrome.ChromeDriver;
import org.openqa.selenium.By;

public class FirstScript {
    public static void main(String[] args) {
        WebDriver driver = new ChromeDriver();
        driver.get("https://www.selenium.dev");
        
        String title = driver.findElement(By.tagName("h1")).getText();
        System.out.println(title);
        
        driver.quit();
    }
}
```

## JavaScript Version

```javascript
const {Builder, By} = require('selenium-webdriver');

(async function firstScript() {
    let driver = await new Builder().forBrowser('chrome').build();
    
    await driver.get('https://www.selenium.dev');
    
    let element = await driver.findElement(By.tagName('h1'));
    console.log(await element.getText());
    
    await driver.quit();
})();
```

## Script ရှင်းလင်းချက်

### 1. Driver ဖန်တီးခြင်း

```python
driver = webdriver.Chrome()      # Chrome
driver = webdriver.Firefox()     # Firefox
driver = webdriver.Edge()        # Edge
driver = webdriver.Safari()      # Safari
```

### 2. Navigation

```python
driver.get("https://example.com")  # URL သို့ သွားခြင်း
```

### 3. Finding Elements

```python
element = driver.find_element(By.ID, "myId")
elements = driver.find_elements(By.CLASS_NAME, "myClass")
```

### 4. Interacting

```python
element.click()                    # Click ခြင်း
element.send_keys("text")          # Type ခြင်း
text = element.text                # Text ရယူခြင်း
value = element.get_attribute("href")  # Attribute ရယူခြင်း
```

### 5. Browser Control

```python
driver.quit()       # Browser ပိတ်ခြင်း (all windows)
driver.close()      # Current window ပိတ်ခြင်း
```

## WebDriver Methods

| Method | ရှင်းလင်းချက် |
|--------|-------------|
| `get(url)` | URL သို့ navigate ခြင်း |
| `getTitle()` | Page title ရယူခြင်း |
| `getCurrentUrl()` | Current URL ရယူခြင်း |
| `getPageSource()` | Page source ရယူခြင်း |
| `findElement()` | Element ရှာဖွေခြင်း |
| `findElements()` | Elements များစွာ ရှာဖွေခြင်း |
| `close()` | Current window ပိတ်ခြင်း |
| `quit()` | All windows ပိတ်ခြင်း |
| `navigate()` | Navigation object |
| `manage()` | Options/cookies စီမံခြင်း |
| `getWindowHandle()` | Current window handle |
| `getWindowHandles()` | All window handles |
| `switchTo()` | Frame/window/alert ပြောင်းခြင်း |

## WebElement Methods

| Method | ရှင်းလင်းချက် |
|--------|-------------|
| `click()` | Element ကို click ခြင်း |
| `sendKeys()` | Text type ခြင်း |
| `clear()` | Input clear ခြင်း |
| `getText()` | Visible text ရယူခြင်း |
| `getAttribute()` | Attribute value ရယူခြင်း |
| `getCssValue()` | CSS value ရယူခြင်း |
| `getTagName()` | Tag name ရယူခြင်း |
| `getSize()` | Element size |
| `getLocation()` | Element location |
| `isDisplayed()` | မြင်ရ/မမြင်ရ |
| `isEnabled()` | Enable/Disable |
| `isSelected()` | Selected/Not selected |
| `submit()` | Form submit ခြင်း |

## Screenshot

```python
# Full page screenshot
driver.save_screenshot("screenshot.png")

# Element screenshot
element = driver.find_element(By.ID, "myElement")
element.screenshot("element.png")
```

---

**နောက် module:** [Locator Strategies →](04-locators.md)
