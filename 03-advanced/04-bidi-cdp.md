# 🔴 Module 04: BiDi & CDP

## BiDi (Bidirectional WebDriver Protocol)

**BiDi** သည် Selenium 4 တွင် မိတ်ဆက်ထားသော modern protocol ဖြစ်ပါသည်။ Browser နှင့် bidirectional communication ပြုလုပ်နိုင်ပါသည်။

## W3C BiDi Features

### Logging

```python
# Console logs ဖမ်းယူခြင်း
driver.on("log.entry.added", lambda entry: print(entry))

# JavaScript errors
driver.on("jserror", lambda error: print(error))
```

### Network

```python
# Network requests ဖမ်းယူခြင်း
driver.on("network.beforeRequestSent", lambda event: print(event))

# Response ကြည့်ခြင်း
driver.on("network.responseCompleted", lambda event: print(event))
```

### Script

```python
# JavaScript call function ခြင်း
result = driver.execute_script("return document.title;")
print(result)

# Async script
driver.set_script_timeout(10)
result = driver.execute_async_script("""
    var callback = arguments[arguments.length - 1];
    setTimeout(function() {
        callback('done');
    }, 1000);
""")
```

### Browsing Context

```python
# Create new context
context = driver.browsing_context.create(type="window")

# Navigate
context.navigate(url="https://example.com")

# Get tree
tree = driver.browsing_context.get_tree()
```

## CDP (Chrome DevTools Protocol)

Chrome/Edge browser အတွက် CDP access ပြုလုပ်နိုင်ပါသည်။

### Network Interception

```python
from selenium.webdriver.chrome.options import Options

options = Options()
options.set_capability('goog:loggingPrefs', {'performance': 'ALL'})

driver = webdriver.Chrome(options=options)
driver.get("https://example.com")

# Network logs ရယူခြင်
logs = driver.get_log('performance')
for entry in logs:
    log = json.loads(entry['message'])['message']
    if log['method'] == 'Network.requestWillBeSent':
        print(log['params']['request']['url'])
```

### Console Logging

```python
options.set_capability('goog:loggingPrefs', {'browser': 'ALL'})

driver = webdriver.Chrome(options=options)
driver.execute_script("console.log('Hello from JS');")

logs = driver.get_log('browser')
for entry in logs:
    print(entry['message'])
```

### Emulation

```python
# Device emulation
driver.execute_cdp_cmd('Emulation.setDeviceMetricsOverride', {
    'width': 375,
    'height': 812,
    'deviceScaleFactor': 3,
    'mobile': True
})

# Geolocation
driver.execute_cdp_cmd('Emulation.setGeolocationOverride', {
    'latitude': 16.8661,
    'longitude': 96.1951,
    'accuracy': 100
})

# Timezone
driver.execute_cdp_cmd('Emulation.setTimezoneOverride', {
    'timezoneId': 'Asia/Yangon'
})
```

### Network Conditions

```python
# Offline mode
driver.execute_cdp_cmd('Network.enable', {})
driver.execute_cdp_cmd('Network.emulateNetworkConditions', {
    'offline': True,
    'latency': 0,
    'downloadThroughput': 0,
    'uploadThroughput': 0
})
```

### Performance Metrics

```python
metrics = driver.execute_cdp_cmd('Performance.getMetrics', {})
for metric in metrics['metrics']:
    print(f"{metric['name']}: {metric['value']}")
```

## JavaScript Execution

### execute_script

```python
# Simple execution
title = driver.execute_script("return document.title;")

# With arguments
element = driver.find_element(By.ID, "myId")
color = driver.execute_script(
    "return arguments[0].style.color;", element)

# Scroll
driver.execute_script("window.scrollTo(0, document.body.scrollHeight);")
```

### execute_async_script

```python
driver.set_script_timeout(10)

result = driver.execute_async_script("""
    var callback = arguments[arguments.length - 1];
    fetch('/api/data')
        .then(response => response.json())
        .then(data => callback(data));
""")
```

## Event Listeners (Selenium 4)

```python
from selenium.webdriver.common.bidi.cdp import CdpBase

# Network events
driver.on("network.requestWillBeSent", lambda event: 
    print(f"Request: {event['request']['url']}"))

# Console events
driver.on("console.messageAdded", lambda message: 
    print(f"Console: {message['text']}"))
```

---

**နောက် module:** [Best Practices →](05-best-practices.md)
