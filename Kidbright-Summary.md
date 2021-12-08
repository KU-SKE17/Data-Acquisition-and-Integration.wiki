## import

```py
from machine import Pin, ADC, PWM
from time import sleep, sleep_ms
import network
from config import WIFI_SSID, WIFI_PASS
from umqtt.robust import MQTTClient
```

## week2

```py
green_led = Pin(12, Pin.OUT)
red_led = Pin(2, Pin.OUT)
red_led.value(1)  # turn off
red_led.value(0)  # turn on
```

## week3

```py
sw1 = Pin(16, Pin.IN)
# resistance of the LDR
# ADC -> R = V/I
# V (0-1.1)
ldr = ADC(Pin(36))  # light_senser dark (0-4095) sunlight
light_lamp = PWM(Pin(25), freq=5000)  # on (0-1023) off
```

## week4

```py
BROKER = "iot.cpe.ku.ac.th"
UNIQUE_ID = "ku/cpe/6210545505/light"
```

```py
# connect Wifi
wlan = network.WLAN(network.STA_IF)
wlan.active(True)
wlan.connect(WIFI_SSID, WIFI_PASS)
# wlan.isconnected()  # loop check
```

```py
# initial mqtt
mqtt = MQTTClient(UNIQUE_ID, BROKER)
mqtt.connect()
led_iot.value(0)

# publish
mqtt.publish(UNIQUE_ID, str(xxx))

# subscribe
def sub_callback(topic, payload):
    if topic == UNIQUE_ID.encode():
        try:
            print(payload)  # bytes
        except ValueError:
            print("ValueError!")

mqtt.set_callback(sub_callback)
mqtt.subscribe(UNIQUE_ID.encode())

while True:
    mqtt.check_msg()
```

## week5

- no loop, no sleep in code
- (reduce possibility for event to interrupted)

## week6

- Node-RED

## week7

- kidbright library

- reader

```py
"light": kb.light()
"temperature": kb.temperature()
```

- matrix: led screen

  ```py
  import kidbright as kb
  import time

  kb.init()
  while True:
      # clear frame buffer
      kb.matrix.fill(0)
      # kb.matrix.text(msg, x, y)
      kb.matrix.text(str(kb.temperature()), 0, 0)
      kb.matrix.show()
      time.sleep(1)
  ```

- buzzer: sound

- imu: moving speed

- publish: JSON format

```py
from umqtt.robust import MQTTClient
import json

data = {
    "light": kb.light(),
    "temperature": kb.temperature()
}
mqtt.publish(UNIQUE_ID, json.dumps(data))
```