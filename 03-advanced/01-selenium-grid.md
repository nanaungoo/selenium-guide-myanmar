# 🔴 Module 01: Selenium Grid

## Selenium Grid ဆိုတာဘာလဲ?

**Selenium Grid** သည် remote machines ပေါ်တွင် WebDriver scripts များကို execute လုပ်ပေးပါသည်။ Client မှ ပို့သော commands များကို remote browser instances သို့ route လုပ်ပေးပါသည်။

## Grid ၏ ရည်ရွယ်ချက်

| Goal | ရှင်းလင်းချက် |
|------|-------------|
| **Parallel Execution** | Multiple machines တွင် parallel test run ခြင်း |
| **Cross-Browser** | Browser versions အမျိုမျိုး test ခြင်း |
| **Cross-Platform** | OS အမျိုမျိုး test ခြင်း |

## Architecture

```
┌─────────────────┐
│   Test Script   │
│   (Client)      │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│     Hub         │
│  (Router/Proxy) │
└────────┬────────┘
         │
    ┌────┼────┐
    ▼    ▼    ▼
┌──────┐┌──────┐┌──────┐
│Node 1││Node 2││Node 3│
│Chrome││Firefox││Edge  │
│Win   ││Linux ││Mac   │
└──────┘└──────┘└──────┘
```

## Grid 4 Setup

### Standalone Mode (Simplest)

```bash
# Standalone server start ခြင်း
java -jar selenium-server-4.27.0.jar standalone
```

### Hub & Node Mode

```bash
# Hub start ခြင်း
java -jar selenium-server-4.27.0.jar hub

# Node register ခြင်း
java -jar selenium-server-4.27.0.jar node --hub http://localhost:4444
```

### Distributed Mode

```bash
# Session Map
java -jar selenium-server-4.27.0.jar sessions

# Session Queue
java -jar selenium-server-4.27.0.jar sessionqueue

# Distributor
java -jar selenium-server-4.27.0.jar distributor --sessions http://localhost:5556

# Router
java -jar selenium-server-4.27.0.jar router --sessions http://localhost:5556 --distributor http://localhost:5557

# Node
java -jar selenium-server-4.27.0.jar node --publish-events tcp://localhost:4442 --subscribe-events tcp://localhost:4443
```

## Grid Configuration

### TOML Configuration

```toml
# config.toml
[server]
port = 4444

[node]
detect-drivers = true
max-sessions = 4

[relay]
url = "http://remote-host:4444"
max-sessions = 2
```

### CLI Options

```bash
java -jar selenium-server-4.27.0.jar standalone \
    --port 4444 \
    --max-sessions 4 \
    --override-max-sessions true
```

## Remote WebDriver

```python
from selenium import webdriver
from selenium.webdriver.common.desired_capabilities import DesiredCapabilities

# Grid သို့ connect ခြင်
driver = webdriver.Remote(
    command_executor='http://localhost:4444/wd/hub',
    desired_capabilities=DesiredCapabilities.CHROME
)

driver.get("https://example.com")
driver.quit()
```

### With Options

```python
from selenium.webdriver.chrome.options import Options

options = Options()
options.add_argument("--headless")

driver = webdriver.Remote(
    command_executor='http://localhost:4444/wd/hub',
    options=options
)
```

## Docker

```yaml
# docker-compose.yml
version: "3"
services:
  hub:
    image: selenium/hub:4.27.0
    ports:
      - "4444:4444"
  
  chrome:
    image: selenium/node-chrome:4.27.0
    depends_on:
      - hub
    environment:
      - SE_EVENT_BUS_HOST=hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
  
  firefox:
    image: selenium/node-firefox:4.27.0
    depends_on:
      - hub
    environment:
      - SE_EVENT_BUS_HOST=hub
      - SE_EVENT_BUS_PUBLISH_PORT=4442
      - SE_EVENT_BUS_SUBSCRIBE_PORT=4443
```

## Grid Status

```bash
# Grid status ကြည့်ခြင်း
curl http://localhost:4444/status

# Grid UI
open http://localhost:4444
```

## GraphQL Support

```bash
# GraphQL query
curl -X POST http://localhost:4444/graphql \
  -H "Content-Type: application/json" \
  -d '{"query": "{ grid { totalSlots, usedSlots } }"}'
```

---

**နောက် module:** [Page Object Model →](02-page-object-model.md)
