# ESP32 MicroPython Programming Basics - Learning Guide

## Table of Contents
1. [Getting Started](#getting-started)
2. [MicroPython Program Structure](#structure)
3. [Basic Concepts](#basics)
4. [Data Types](#datatypes)
5. [Control Structures](#control)
6. [Digital I/O](#digital)
7. [Analog I/O](#analog)
8. [Built-in Functions](#functions)
9. [Common Components](#components)
10. [WiFi Basics](#wifi)

---

## <a name="getting-started"></a>1. Getting Started

### What You'll Need
- **ESP32 Development Board** (ESP32-DevKitC or NodeMCU-32S)
- **USB Cable** (usually micro-USB or USB-C depending on your board)
- **Thonny IDE** (free Python editor with MicroPython support)
- **Components:** Breadboard, LEDs, resistors, buttons, wires, buzzer

### Initial Setup Steps

1. **Install Thonny IDE**
   - Download from [thonny.org](https://thonny.org)
   - Install and open Thonny

2. **Install MicroPython on ESP32**
   - Connect ESP32 to computer via USB
   - In Thonny: Tools → Options → Interpreter
   - Select "MicroPython (ESP32)"
   - Click "Install or update MicroPython"
   - Select your board's port and click Install

3. **Test Connection**
   - Open Thonny
   - In the Shell (bottom window), type: `print("Hello ESP32!")`
   - Press Enter - you should see the output!

---

## <a name="structure"></a>2. MicroPython Program Structure

Unlike Arduino, MicroPython programs are more flexible. You have two main options:

### Option 1: Direct Execution (REPL)
Type commands directly in the Shell for instant results:
```python
>>> print("Hello!")
Hello!
>>> 2 + 2
4
```

### Option 2: Script Files
Save programs as files that run automatically:

**main.py** - Runs automatically when ESP32 boots
```python
# Import libraries at the top
from machine import Pin
import time

# Setup code
led = Pin(2, Pin.OUT)

# Main loop
while True:
    led.on()
    time.sleep(1)
    led.off()
    time.sleep(1)
```

**Key Differences from Arduino:**
- No separate `setup()` and `loop()` functions (but you can create them if you want)
- More flexible structure
- Can run code interactively in the REPL

---

## <a name="basics"></a>3. Basic Concepts

### Comments
Comments help explain your code. Python ignores them.

```python
# This is a single-line comment

"""
This is a
multi-line comment
"""
```

### Variables
Variables store information. Python automatically detects the type!

```python
led_pin = 2              # Integer (whole number)
brightness = 0.5         # Float (decimal)
is_on = True             # Boolean (True or False)
message = "Hello"        # String (text)
```

**Key Point:** In Python, you don't need to declare types. Just assign values!

### Indentation is Important!
Python uses indentation (spaces) to group code blocks:

```python
if temperature > 30:
    print("Hot!")        # This is inside the if
    turn_on_fan()        # This too
print("Done")            # This is outside
```

**Rule:** Use 4 spaces (or 1 Tab) for indentation. Be consistent!

---

## <a name="datatypes"></a>4. Data Types

### Common Data Types

| Type | Description | Example | Notes |
|------|-------------|---------|-------|
| `int` | Whole numbers | `age = 10` | Any size |
| `float` | Decimal numbers | `temp = 23.5` | Has decimals |
| `bool` | True or False | `is_on = True` | Capital T and F |
| `str` | Text | `name = "ESP32"` | Use quotes |
| `list` | Collection of items | `pins = [2, 4, 5]` | Can change |
| `tuple` | Fixed collection | `rgb = (255, 0, 0)` | Cannot change |
| `dict` | Key-value pairs | `config = {"led": 2}` | Like a lookup table |

### Working with Lists
Lists are super useful for storing multiple values:

```python
pins = [2, 4, 5, 18, 19]
print(pins[0])        # Get first item: 2
print(pins[-1])       # Get last item: 19
pins.append(21)       # Add to end
print(len(pins))      # How many items: 6
```

### String Operations
```python
message = "Hello"
print(message + " World")     # Combine: "Hello World"
print(message * 3)            # Repeat: "HelloHelloHello"
print(len(message))           # Length: 5
print(message.upper())        # Uppercase: "HELLO"
```

---

## <a name="control"></a>5. Control Structures

### If Statements
Make decisions in your code:

```python
if temperature > 30:
    print("It's hot!")
    turn_on_fan()
```

### If-Elif-Else
Multiple conditions (note: it's `elif`, not `else if`):

```python
if temperature > 30:
    fan_speed = 100
elif temperature > 20:
    fan_speed = 50
else:
    fan_speed = 0
```

### Comparison Operators
```python
==   # Equal to
!=   # Not equal to
>    # Greater than
<    # Less than
>=   # Greater than or equal
<=   # Less than or equal
```

### Logical Operators
```python
and  # Both must be True
or   # At least one must be True
not  # Opposite

# Examples:
if temp > 20 and humidity > 60:
    print("Hot and humid")

if button1 or button2:
    print("At least one button pressed")

if not is_sleeping:
    print("Awake!")
```

### For Loops
Repeat something a specific number of times:

```python
# Count from 0 to 9
for i in range(10):
    print(i)
    blink_led()

# Count from 1 to 5
for i in range(1, 6):
    print(i)

# Loop through a list
pins = [2, 4, 5]
for pin in pins:
    print(f"Setting up pin {pin}")
```

### While Loops
Repeat while a condition is True:

```python
count = 0
while count < 10:
    print(count)
    count += 1  # Same as: count = count + 1

# Or infinite loop (common in embedded programming)
while True:
    # Keep doing this forever
    check_sensors()
    time.sleep(0.1)
```

---

## <a name="digital"></a>6. Digital Input/Output

Digital means **ON or OFF** (1 or 0, True or False).

### Setting Up a Pin

```python
from machine import Pin

# Output pin (to control LED, buzzer, etc.)
led = Pin(2, Pin.OUT)

# Input pin (to read button, sensor, etc.)
button = Pin(4, Pin.IN, Pin.PULL_UP)
```

**Common ESP32 Pins:**
- GPIO 2: Built-in LED on many boards
- GPIO 4, 5, 12-19, 21-23, 25-27, 32-33: Safe for general use
- **Avoid:** GPIO 0, 6-11 (used for boot/flash)

### Digital Output
Turn things on or off:

```python
from machine import Pin
import time

led = Pin(2, Pin.OUT)

led.on()          # Turn ON (3.3V)
led.off()         # Turn OFF (0V)

# Or use value()
led.value(1)      # ON
led.value(0)      # OFF
```

**Example - Blink LED:**
```python
from machine import Pin
import time

led = Pin(2, Pin.OUT)

while True:
    led.on()
    time.sleep(1)      # Wait 1 second
    led.off()
    time.sleep(1)
```

### Digital Input
Read button states:

```python
from machine import Pin

# PULL_UP means button is HIGH when not pressed
button = Pin(4, Pin.IN, Pin.PULL_UP)

if button.value() == 0:  # 0 means pressed (pulled to ground)
    print("Button pressed!")
```

**Complete Button Example:**
```python
from machine import Pin
import time

button = Pin(4, Pin.IN, Pin.PULL_UP)
led = Pin(2, Pin.OUT)

while True:
    if button.value() == 0:  # Button pressed
        led.on()
    else:
        led.off()
    time.sleep(0.1)  # Small delay to avoid reading too fast
```

---

## <a name="analog"></a>7. Analog Input/Output

### Analog Input (ADC - Analog to Digital Converter)
Read sensor values from 0 to 4095 (12-bit resolution):

```python
from machine import Pin, ADC
import time

# Create ADC object on pin 34
pot = ADC(Pin(34))
pot.atten(ADC.ATTN_11DB)  # Set range to 0-3.3V

while True:
    value = pot.read()  # Read value (0 to 4095)
    print(f"Sensor value: {value}")
    time.sleep(0.5)
```

**ADC-capable pins:** 32, 33, 34, 35, 36, 39

**Important:** Pins 34-39 are input-only (can't do output)

### Converting ADC to Voltage
```python
adc_value = pot.read()
voltage = (adc_value / 4095) * 3.3
print(f"Voltage: {voltage:.2f}V")
```

### Analog Output (PWM - Pulse Width Modulation)
Control LED brightness or motor speed (0 to 1023):

```python
from machine import Pin, PWM
import time

# Create PWM object
led = PWM(Pin(2))
led.freq(1000)  # Set frequency to 1000 Hz

# Set brightness (duty cycle)
led.duty(512)   # Half brightness (0 to 1023)
led.duty(1023)  # Full brightness
led.duty(0)     # Off
```

**Fade LED Example:**
```python
from machine import Pin, PWM
import time

led = PWM(Pin(2))
led.freq(1000)

while True:
    # Fade in
    for brightness in range(0, 1024, 10):
        led.duty(brightness)
        time.sleep(0.02)
    
    # Fade out
    for brightness in range(1023, -1, -10):
        led.duty(brightness)
        time.sleep(0.02)
```

### Mapping Values
Convert one range to another:

```python
def map_value(x, in_min, in_max, out_min, out_max):
    return (x - in_min) * (out_max - out_min) / (in_max - in_min) + out_min

# Example: Convert ADC reading (0-4095) to LED brightness (0-1023)
adc_value = pot.read()
brightness = int(map_value(adc_value, 0, 4095, 0, 1023))
led.duty(brightness)
```

---

## <a name="functions"></a>8. Built-in Functions & Libraries

### Time Functions

```python
import time

time.sleep(1)           # Pause for 1 second
time.sleep(0.5)         # Pause for 0.5 seconds
time.sleep_ms(100)      # Pause for 100 milliseconds
time.sleep_us(1000)     # Pause for 1000 microseconds

# Get current time (milliseconds since boot)
current_time = time.ticks_ms()
```

### Math Functions

```python
import math
import random

# Math operations
result = abs(-10)           # Absolute value: 10
root = math.sqrt(25)        # Square root: 5.0
power = math.pow(2, 3)      # 2 to the power of 3: 8.0
rounded = round(3.7)        # Round: 4

# Min/Max
minimum = min(5, 10, 3)     # Returns 3
maximum = max(5, 10, 3)     # Returns 10

# Random numbers
dice = random.randint(1, 6)         # Random integer from 1 to 6
chance = random.random()            # Random float from 0.0 to 1.0
pick = random.choice([1, 2, 3])     # Pick random from list
```

### String Formatting (f-strings)
Make readable output easily:

```python
name = "ESP32"
temperature = 23.5

print(f"Hello {name}!")                    # Hello ESP32!
print(f"Temp: {temperature}°C")            # Temp: 23.5°C
print(f"Temp: {temperature:.1f}°C")        # Temp: 23.5°C (1 decimal)
print(f"Count: {count:03d}")               # Count: 007 (3 digits, padded)
```

### Creating Your Own Functions

```python
def blink_led(pin, times):
    """Blink an LED a specific number of times"""
    led = Pin(pin, Pin.OUT)
    for i in range(times):
        led.on()
        time.sleep(0.5)
        led.off()
        time.sleep(0.5)

# Use the function
blink_led(2, 5)  # Blink LED on pin 2 five times
```

### Serial Output (USB)
Print to the Thonny Shell for debugging:

```python
print("Hello!")                    # Simple message
print("Temperature:", temp)        # Print variable
print(f"Temp: {temp}°C")          # Formatted string

# These all appear in Thonny's Shell window
```

---

## <a name="components"></a>9. Common Components Reference

### LED (Light)
```python
from machine import Pin

led = Pin(2, Pin.OUT)
led.on()   # Turn on
led.off()  # Turn off
```

### Button
```python
from machine import Pin

button = Pin(4, Pin.IN, Pin.PULL_UP)

if button.value() == 0:
    print("Button pressed!")
```

### Potentiometer (Dial/Knob)
```python
from machine import Pin, ADC

pot = ADC(Pin(34))
pot.atten(ADC.ATTN_11DB)

value = pot.read()  # 0 to 4095
print(f"Position: {value}")
```

### Buzzer (Sound)
```python
from machine import Pin, PWM
import time

buzzer = PWM(Pin(25))

# Play a tone
buzzer.freq(440)    # 440 Hz (musical note A)
buzzer.duty(512)    # 50% duty cycle (volume)
time.sleep(1)
buzzer.duty(0)      # Stop sound

# Play different notes
notes = {
    'C': 262, 'D': 294, 'E': 330, 'F': 349,
    'G': 392, 'A': 440, 'B': 494
}

buzzer.freq(notes['C'])
buzzer.duty(512)
time.sleep(0.5)
buzzer.duty(0)
```

### Servo Motor (Movement)
```python
from machine import Pin, PWM

servo = PWM(Pin(18))
servo.freq(50)  # 50 Hz for servos

def set_angle(angle):
    # Convert angle (0-180) to duty cycle (26-128)
    duty = int(26 + (angle / 180) * 102)
    servo.duty(duty)

set_angle(0)    # Minimum position
set_angle(90)   # Center position
set_angle(180)  # Maximum position
```

### DHT11/DHT22 Temperature & Humidity Sensor
```python
from machine import Pin
import dht
import time

sensor = dht.DHT11(Pin(4))  # or dht.DHT22(Pin(4))

while True:
    sensor.measure()
    temp = sensor.temperature()      # Celsius
    humidity = sensor.humidity()     # Percentage
    print(f"Temp: {temp}°C, Humidity: {humidity}%")
    time.sleep(2)
```

### Ultrasonic Distance Sensor (HC-SR04)
```python
from machine import Pin
import time

trigger = Pin(5, Pin.OUT)
echo = Pin(18, Pin.IN)

def get_distance():
    # Send pulse
    trigger.off()
    time.sleep_us(2)
    trigger.on()
    time.sleep_us(10)
    trigger.off()
    
    # Measure echo
    while echo.value() == 0:
        pulse_start = time.ticks_us()
    while echo.value() == 1:
        pulse_end = time.ticks_us()
    
    # Calculate distance
    pulse_duration = time.ticks_diff(pulse_end, pulse_start)
    distance = (pulse_duration * 0.0343) / 2  # cm
    return distance

print(f"Distance: {get_distance():.1f} cm")
```

---

## <a name="wifi"></a>10. WiFi Basics (ESP32 Superpower!)

The ESP32 has built-in WiFi - this is what makes it special!

### Connect to WiFi
```python
import network
import time

# Create WiFi object
wifi = network.WLAN(network.STA_IF)
wifi.active(True)

# Connect to your network
wifi.connect('YOUR_WIFI_NAME', 'YOUR_PASSWORD')

# Wait for connection
while not wifi.isconnected():
    print("Connecting...")
    time.sleep(1)

print("Connected!")
print(f"IP Address: {wifi.ifconfig()[0]}")
```

### Simple Web Server (Control LED from Browser!)
```python
import network
import socket
from machine import Pin

# Setup LED
led = Pin(2, Pin.OUT)

# Connect to WiFi (add your credentials)
wifi = network.WLAN(network.STA_IF)
wifi.active(True)
wifi.connect('YOUR_WIFI', 'YOUR_PASSWORD')

while not wifi.isconnected():
    pass

print(f"Connected! Go to: http://{wifi.ifconfig()[0]}")

# Create web server
s = socket.socket()
s.bind(('', 80))
s.listen(5)

while True:
    conn, addr = s.accept()
    request = conn.recv(1024).decode()
    
    # Check if request contains /on or /off
    if '/on' in request:
        led.on()
        status = "ON"
    elif '/off' in request:
        led.off()
        status = "OFF"
    else:
        status = "?" 
    
    # Send HTML response
    html = f"""
    <html>
        <body>
            <h1>ESP32 LED Control</h1>
            <p>LED is: {status}</p>
            <a href="/on"><button>Turn ON</button></a>
            <a href="/off"><button>Turn OFF</button></a>
        </body>
    </html>
    """
    
    conn.send('HTTP/1.1 200 OK\n')
    conn.send('Content-Type: text/html\n')
    conn.send('Connection: close\n\n')
    conn.sendall(html)
    conn.close()
```

---

## Quick Reference Cheat Sheet

### Pin Setup
```python
from machine import Pin, ADC, PWM

output_pin = Pin(2, Pin.OUT)           # Digital output
input_pin = Pin(4, Pin.IN, Pin.PULL_UP) # Digital input
analog_in = ADC(Pin(34))               # Analog input
pwm_out = PWM(Pin(2))                  # PWM output
```

### Digital Control
```python
pin.on()              # Turn on
pin.off()             # Turn off
pin.value(1)          # Set high
pin.value(0)          # Set low
state = pin.value()   # Read state
```

### Analog Control
```python
adc.read()            # Read 0-4095
pwm.freq(1000)        # Set frequency
pwm.duty(512)         # Set duty cycle (0-1023)
```

### Common Imports
```python
from machine import Pin, ADC, PWM
import time
import random
import math
```

---

## Tips for Learning

1. **Use the REPL:** Type commands directly to see instant results
2. **Start Simple:** Blink one LED before building complex projects
3. **Print Everything:** Use `print()` liberally to understand what's happening
4. **Save Your Work:** Save working code before making changes
5. **Comment Your Code:** Explain what each part does with `#` comments
6. **Test Frequently:** Run your code often to catch errors early

## Common Mistakes to Avoid

1. **Indentation errors:** Python requires consistent spacing (use 4 spaces)
2. **Forgetting to import:** Always import libraries at the top
3. **Case sensitivity:** `pin.On()` won't work, use `pin.on()`
4. **Wrong pin numbers:** Check your wiring matches your code
5. **Using input-only pins for output:** Pins 34-39 can only read, not write
6. **Forgetting `time.sleep()`:** Without delays, loops run too fast to see

## Common Python Syntax

```python
# Variables (no type declaration needed)
x = 10
name = "ESP32"

# Lists
pins = [2, 4, 5]
pins.append(18)

# Loops
for i in range(10):
    print(i)

while True:
    do_something()

# If statements (note the colon and indentation!)
if x > 5:
    print("Big")
elif x > 2:
    print("Medium")
else:
    print("Small")

# Functions
def my_function(parameter):
    result = parameter * 2
    return result
```

---

## Debugging Tips

### If code doesn't work:
1. Check the Shell for error messages
2. Make sure ESP32 is connected (look for port in Thonny)
3. Try pressing the "Stop/Restart" button in Thonny
4. Add `print()` statements to see where code stops
5. Check wiring - use a multimeter if available

### Common Error Messages:
- `IndentationError`: Fix spacing (use 4 spaces per level)
- `NameError`: Variable not defined, check spelling
- `SyntaxError`: Missing colon, parenthesis, or quote
- `ImportError`: Library not available or typo in import
- `OSError`: Hardware problem, check wiring

---

**Remember:** Programming is learning by doing. Every error is a lesson. Start simple, test often, and have fun building cool projects!
