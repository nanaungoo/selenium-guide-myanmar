# 🔴 Module 03: Browser Configuration

## Browser Options

Browser တစ်ခုချင်းစီအတွက် options များ configure လုပ်နိုင်ပါသည်။

## Chrome Options

```python
from selenium.webdriver.chrome.options import Options

options = Options()

# Headless mode
options.add_argument("--headless=new")

# Window size
options.add_argument("--window-size=1920,1080")

# Disable extensions
options.add_argument("--disable-extensions")

# No sandbox
options.add_argument("--no-sandbox")

# Disable dev shm usage
options.add_argument("--disable-dev-shm-usage")

# User agent
options.add_argument("user-agent=MyAgent/1.0")

# Proxy
options.add_argument("--proxy-server=http://proxy:8080")

# Incognito
options.add_argument("--incognito")

# Disable GPU
options.add_argument("--disable-gpu")

# Language
options.add_argument("--lang=en-US")

# Experimental options
options.add_experimental_option("prefs", {
    "download.default_directory": "/downloads",
    "download.prompt_for_download": False,
})

# Binary location
options.binary_location = "/path/to/chrome"

driver = webdriver.Chrome(options=options)
```

## Firefox Options

```python
from selenium.webdriver.firefox.options import Options

options = Options()

# Headless
options.add_argument("--headless")

# Profile
options.add_argument("-profile")
options.add_argument("/path/to/profile")

# Preferences
options.set_preference("browser.download.folderList", 2)
options.set_preference("browser.download.dir", "/downloads")
options.set_preference("browser.helperApps.neverAsk.saveToDisk", "application/pdf")

driver = webdriver.Firefox(options=options)
```

## Edge Options

```python
from selenium.webdriver.edge.options import Options

options = Options()
options.add_argument("--headless")
options.add_argument("--inprivate")

driver = webdriver.Edge(options=options)
```

## Desired Capabilities

```python
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities

caps = DesiredCapabilities.CHROME.copy()
caps['pageLoadStrategy'] = 'eager'

driver = webdriver.Chrome(desired_capabilities=caps)
```

### Page Load Strategy

| Strategy | ရှင်းလင်းချက် |
|----------|-------------|
| `normal` | Full page load (default) |
| `eager` | DOM ready, images may not load |
| `none` | No waiting |

## Service Configuration

```python
from selenium.webdriver.chrome.service import Service

service = Service(
    executable_path="/path/to/chromedriver",
    port=9515,
    log_output="chromedriver.log"
)

driver = webdriver.Chrome(service=service)
```

## HTTP Client Configuration

```python
from selenium.webdriver.chrome.service import Service
from seleniumwire import webdriver  # For proxy/intercept

# Custom timeout
service = Service()
driver = webdriver.Chrome(service=service)
driver.set_page_load_timeout(30)
driver.set_script_timeout(30)
```

## Window Management

```python
# Window size
driver.set_window_size(1920, 1080)

# Window position
driver.set_window_position(0, 0)

# Maximize
driver.maximize_window()

# Minimize
driver.minimize_window()

# Fullscreen
driver.fullscreen_window()

# Get window size
size = driver.get_window_size()
print(size['width'], size['height'])
```

## Proxy Configuration

```python
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--proxy-server=http://proxy:8080")

# With auth
# Use selenium-wire package
```

## Timeouts

```python
# Page load timeout
driver.set_page_load_timeout(30)

# Script timeout
driver.set_script_timeout(30)

# Implicit wait
driver.implicitly_wait(10)
```

---

**နောက် module:** [BiDi & CDP →](04-bidi-cdp.md)
