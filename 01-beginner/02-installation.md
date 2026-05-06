# 🟢 Module 02: Installation

## Installation Components

Selenium setup အတွက် အောက်ပါ components ၃ ခု လိုအပ်ပါသည် —

1. **Language Bindings** — သင့် programming language အတွက် Selenium library
2. **Browser** — Automate လုပ်မည့် browser
3. **Browser Driver** — Browser ကို control လုပ်သော driver

## Selenium Manager (Selenium 4.6+)

Selenium 4.6 မှစပြီး **Selenium Manager** သည် drivers နှင့် browsers များကို **automatically manage** လုပ်ပေးပါသည်။ Manual download လုပ်စရာမလိုပါ။

## Java

### Maven

```xml
<dependency>
    <groupId>org.seleniumhq.selenium</groupId>
    <artifactId>selenium-java</artifactId>
    <version>4.27.0</version>
</dependency>
```

### Gradle

```groovy
implementation 'org.seleniumhq.selenium:selenium-java:4.27.0'
```

## Python

```bash
pip install selenium
```

## C# (.NET)

```bash
dotnet add package Selenium.WebDriver
```

## Ruby

```bash
gem install selenium-webdriver
```

## JavaScript (Node.js)

```bash
npm install selenium-webdriver
```

## Browser Drivers (Manual)

> Selenium Manager ကို အသုံးပြုပါက manual install မလိုပါ။

### ChromeDriver

```bash
# Download
# https://chromedriver.chromium.org/downloads

# PATH ထဲထည့်ခြင်း
export PATH=$PATH:/path/to/chromedriver
```

### GeckoDriver (Firefox)

```bash
# Download
# https://github.com/mozilla/geckodriver/releases

# PATH ထဲထည့်ခြင်း
export PATH=$PATH:/path/to/geckodriver
```

### EdgeDriver

```bash
# Download
# https://developer.microsoft.com/en-us/microsoft-edge/tools/webdriver/
```

## Verification

```python
# Python
from selenium import webdriver
driver = webdriver.Chrome()
driver.get("https://www.selenium.dev")
print(driver.title)
driver.quit()
```

```java
// Java
WebDriver driver = new ChromeDriver();
driver.get("https://www.selenium.dev");
System.out.println(driver.getTitle());
driver.quit();
```

```javascript
// JavaScript
const {Builder} = require('selenium-webdriver');
let driver = await new Builder().forBrowser('chrome').build();
await driver.get('https://www.selenium.dev');
console.log(await driver.getTitle());
await driver.quit();
```

---

**နောက် module:** [ပထမဆုံး Script →](03-first-script.md)
