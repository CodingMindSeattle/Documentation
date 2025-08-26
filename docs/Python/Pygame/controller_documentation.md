# Nintendo Switch Pro Controller with Pygame

> **Note:** This document contains code examples for illustration purposes. These examples are meant to be copied and used in your own Python scripts, where variables like `pygame` and `controller` would be properly defined. The examples assume you have already initialized Pygame and set up a controller variable as shown in the initialization examples.

## Table of Contents

- [Introduction](#introduction)
- [Getting Started](#getting-started)
  - [Installation](#installation)
  - [Controller Connection](#controller-connection)
- [Using the Controller with Pygame](#using-the-controller-with-pygame)
  - [Initializing Pygame and Joystick](#initializing-pygame-and-joystick)
  - [Detecting Connected Controllers](#detecting-connected-controllers)
  - [Reading Button Inputs](#reading-button-inputs)
  - [Reading Joystick Axes](#reading-joystick-axes)
  - [Reading D-pad (Hat) Inputs](#reading-d-pad-hat-inputs)
- [Button Mapping Reference](#button-mapping-reference)
  - [Button ID Table](#button-id-table)
  - [Joystick Axes](#joystick-axes)
  - [Hat (D-pad) Values](#hat-d-pad-values)
- [Example Code](#example-code)
  - [Basic Controller Detection](#basic-controller-detection)
  - [Button Press Detection](#button-press-detection)
  - [Joystick Position Reading](#joystick-position-reading)
  - [Complete Example](#complete-example)
- [Troubleshooting](#troubleshooting)
  - [Common Issues](#common-issues)
  - [Platform-Specific Considerations](#platform-specific-considerations)

## Introduction

The Nintendo Switch Pro Controller is a high-quality game controller that can be used with Python applications through the Pygame library. This document provides comprehensive documentation on how to use the controller with Pygame, including code examples and a complete reference of button mappings.

## Getting Started

### Installation

Before you can use the Nintendo Switch Pro Controller with Pygame, you need to install the required software:

1. Install Python (version 3.6 or higher recommended)
2. Install Pygame:

   ```bash
   pip install pygame
   ```

### Controller Connection

The Nintendo Switch Pro Controller can be connected to your computer in two ways:

1. **USB Connection**: Connect the controller to your computer using a USB-C cable.
2. **Bluetooth Connection**:
   - Put the controller in pairing mode by pressing and holding the small pairing button on the top of the controller.
   - Use your operating system's Bluetooth settings to pair with the controller.

## Using the Controller with Pygame

### Initializing Pygame and Joystick

To use the controller with Pygame, you need to initialize both Pygame and the joystick module:

```python
import pygame

# Initialize Pygame
pygame.init()

# Initialize the joystick module
pygame.joystick.init()
```

### Detecting Connected Controllers

You can check if any controllers are connected and get information about them:

```python
# Get the number of connected joysticks/controllers
joystick_count = pygame.joystick.get_count()
print(f"Number of controllers connected: {joystick_count}")

if joystick_count > 0:
    # Initialize the first joystick
    controller = pygame.joystick.Joystick(0)
    controller.init()
    
    # Get controller name
    controller_name = controller.get_name()
    print(f"Controller detected: {controller_name}")
    
    # Get number of buttons, axes, and hats
    num_buttons = controller.get_numbuttons()
    num_axes = controller.get_numaxes()
    num_hats = controller.get_numhats()
    print(f"Buttons: {num_buttons}, Axes: {num_axes}, Hats: {num_hats}")
```

### Reading Button Inputs

To read button inputs from the controller:

```python
# Get button states (0 = Released, 1 = Pressed)
for i in range(controller.get_numbuttons()):
    button_state = controller.get_button(i)
    if button_state:
        print(f"Button {i} is pressed")
```

### Reading Joystick Axes

To read joystick axes (analog sticks and triggers):

```python
# Get joystick axes values (range from -1.0 to 1.0)
for i in range(controller.get_numaxes()):
    axis_value = controller.get_axis(i)
    print(f"Axis {i} value: {axis_value:.4f}")
```

### Reading D-pad (Hat) Inputs

To read D-pad inputs (represented as "hat" in Pygame):

```python
# Get hat (D-pad) values
# Hat values are returned as tuples of (x, y) where:
# x: -1 = left, 0 = centered, 1 = right
# y: -1 = down, 0 = centered, 1 = up
for i in range(controller.get_numhats()):
    hat_value = controller.get_hat(i)
    print(f"Hat {i} value: {hat_value}")
```

## Button Mapping Reference

### Button ID Table

The Nintendo Switch Pro Controller has the following button mappings in Pygame:

| Button ID | Button Name | Description |
|-----------|-------------|-------------|
| 0         | A           | Primary action button (right) |
| 1         | B           | Secondary action button (bottom) |
| 2         | X           | Tertiary action button (top) |
| 3         | Y           | Quaternary action button (left) |
| 4         | Minus       | Small button on the left side |
| 5         | Home        | Home button with Nintendo logo |
| 6         | Plus        | Small button on the right side |
| 7         | L Stick     | Left joystick press |
| 8         | R Stick     | Right joystick press |
| 9         | L           | Left shoulder button |
| 10        | R           | Right shoulder button |
| 11        | D UP        | D-pad up direction |
| 12        | D DOWN      | D-pad down direction |
| 13        | D LEFT      | D-pad left direction |
| 14        | D RIGHT     | D-pad right direction |
| 15        | Capture     | Screenshot/capture button |

**Note**: Button mappings may vary slightly depending on your operating system, drivers, and Pygame version. The mappings above are based on the most common configuration.

### Joystick Axes

The Nintendo Switch Pro Controller typically has 6 axes:

| Axis ID | Description | Range | Notes |
|---------|-------------|-------|-------|
| 0       | Left Stick X | -1.0 (left) to 1.0 (right) | Horizontal movement of left stick |
| 1       | Left Stick Y | -1.0 (up) to 1.0 (down) | Vertical movement of left stick |
| 2       | Right Stick X | -1.0 (left) to 1.0 (right) | Horizontal movement of right stick |
| 3       | Right Stick Y | -1.0 (up) to 1.0 (down) | Vertical movement of right stick |
| 4       | ZL Trigger | -1.0 (released) to 1.0 (fully pressed) | Left trigger |
| 5       | ZR Trigger | -1.0 (released) to 1.0 (fully pressed) | Right trigger |

**Note**: The Y-axis values might be inverted on some systems (1.0 for up, -1.0 for down).

### Hat (D-pad) Values

The D-pad is represented as a "hat" in Pygame. Hat values are returned as tuples of (x, y) where:

| Hat Value | Description |
|-----------|-------------|
| (0, 0)    | D-pad centered (no direction pressed) |
| (0, 1)    | D-pad up |
| (1, 0)    | D-pad right |
| (0, -1)   | D-pad down |
| (-1, 0)   | D-pad left |
| (1, 1)    | D-pad up-right |
| (1, -1)   | D-pad down-right |
| (-1, -1)  | D-pad down-left |
| (-1, 1)   | D-pad up-left |

**Note**: On some systems, the D-pad might be represented as buttons (IDs 11-14) instead of a hat.

## Example Code

### Basic Controller Detection

```python
import pygame
import sys

# Initialize Pygame and joystick module
pygame.init()
pygame.joystick.init()

# Check if any controllers are connected
joystick_count = pygame.joystick.get_count()
if joystick_count == 0:
    print("No controllers connected!")
    sys.exit()

# Initialize the first controller
joystick = pygame.joystick.Joystick(0)
joystick.init()

# Print controller information
print(f"Controller detected: {joystick.get_name()}")
print(f"Number of buttons: {joystick.get_numbuttons()}")
print(f"Number of axes: {joystick.get_numaxes()}")
print(f"Number of hats: {joystick.get_numhats()}")
```

### Button Press Detection

```python
import pygame
import sys

# Initialize Pygame
pygame.init()
pygame.joystick.init()

# Set up a simple display (required for event handling)
screen = pygame.display.set_mode((400, 300))
pygame.display.set_caption("Controller Button Test")

# Button mapping for Nintendo Switch Pro Controller
button_mapping = {
    0: "A", 1: "B", 2: "X", 3: "Y",
    4: "Minus", 5: "Home", 6: "Plus",
    7: "L Stick", 8: "R Stick",
    9: "L", 10: "R",
    11: "D UP", 12: "D DOWN", 13: "D LEFT", 14: "D RIGHT",
    15: "Capture"
}

# Initialize controller if available
if pygame.joystick.get_count() > 0:
    joystick = pygame.joystick.Joystick(0)
    joystick.init()
    print(f"Controller detected: {joystick.get_name()}")
else:
    print("No controller detected!")
    sys.exit()

# Main loop
running = True
clock = pygame.time.Clock()

while running:
    # Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        elif event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                running = False
    
    # Get button states
    for i in range(joystick.get_numbuttons()):
        if joystick.get_button(i):
            button_name = button_mapping.get(i, f"Button {i}")
            print(f"{button_name} (ID: {i}) is pressed")
    
    # Cap the frame rate
    clock.tick(60)

# Clean up
pygame.quit()
sys.exit()
```

### Joystick Position Reading

```python
import pygame
import sys

# Initialize Pygame
pygame.init()
pygame.joystick.init()

# Set up a simple display
screen = pygame.display.set_mode((400, 300))
pygame.display.set_caption("Joystick Test")

# Initialize controller if available
if pygame.joystick.get_count() > 0:
    joystick = pygame.joystick.Joystick(0)
    joystick.init()
    print(f"Controller detected: {joystick.get_name()}")
else:
    print("No controller detected!")
    sys.exit()

# Main loop
running = True
clock = pygame.time.Clock()

while running:
    # Handle events
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
        elif event.type == pygame.KEYDOWN:
            if event.key == pygame.K_ESCAPE:
                running = False
    
    # Clear the screen
    screen.fill((255, 255, 255))
    
    # Get joystick axes values
    if joystick.get_numaxes() >= 4:  # Ensure we have enough axes
        left_x = joystick.get_axis(0)
        left_y = joystick.get_axis(1)
        right_x = joystick.get_axis(2)
        right_y = joystick.get_axis(3)
        
        # Print joystick positions (only when they change significantly)
        if abs(left_x) > 0.1 or abs(left_y) > 0.1:
            print(f"Left stick: X={left_x:.2f}, Y={left_y:.2f}")
        
        if abs(right_x) > 0.1 or abs(right_y) > 0.1:
            print(f"Right stick: X={right_x:.2f}, Y={right_y:.2f}")
        
        # Get trigger values if available
        if joystick.get_numaxes() >= 6:
            zl = (joystick.get_axis(4) + 1) / 2  # Convert from -1,1 to 0,1
            zr = (joystick.get_axis(5) + 1) / 2
            
            if zl > 0.1:
                print(f"ZL trigger: {zl:.2f}")
            if zr > 0.1:
                print(f"ZR trigger: {zr:.2f}")
    
    # Update the display
    pygame.display.flip()
    
    # Cap the frame rate
    clock.tick(60)

# Clean up
pygame.quit()
sys.exit()
```

### Complete Example

Here's a complete example that demonstrates reading all inputs from a Nintendo Switch Pro Controller:

```python
import pygame
import sys

# Initialize Pygame
pygame.init()
pygame.joystick.init()

# Set up the display
WIDTH, HEIGHT = 800, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
pygame.display.set_caption("Nintendo Switch Pro Controller Demo")

# Colors
BLACK = (0, 0, 0)
WHITE = (255, 255, 255)
RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)

# Font
font = pygame.font.Font(None, 36)

# Button mapping for Nintendo Switch Pro Controller
button_mapping = {
    0: "A", 1: "B", 2: "X", 3: "Y",
    4: "Minus", 5: "Home", 6: "Plus",
    7: "L Stick", 8: "R Stick",
    9: "L", 10: "R",
    11: "D UP", 12: "D DOWN", 13: "D LEFT", 14: "D RIGHT",
    15: "Capture"
}

def main():
    # Check if any joysticks/controllers are connected
    joystick_count = pygame.joystick.get_count()
    if joystick_count == 0:
        print("No joysticks connected!")
        text = font.render("No controllers detected. Please connect a controller.", True, RED)
        text_rect = text.get_rect(center=(WIDTH // 2, HEIGHT // 2))
        screen.blit(text, text_rect)
        pygame.display.flip()
        pygame.time.wait(5000)
        return
    
    # Initialize the first joystick
    joystick = pygame.joystick.Joystick(0)
    joystick.init()
    
    # Get controller name
    controller_name = joystick.get_name()
    print(f"Controller detected: {controller_name}")
    
    # Main game loop
    running = True
    clock = pygame.time.Clock()
    
    while running:
        # Handle events
        for event in pygame.event.get():
            if event.type == pygame.QUIT:
                running = False
            elif event.type == pygame.KEYDOWN:
                if event.key == pygame.K_ESCAPE:
                    running = False
        
        # Clear the screen
        screen.fill(WHITE)
        
        # Display controller name
        name_text = font.render(f"Controller: {controller_name}", True, BLACK)
        screen.blit(name_text, (20, 20))
        
        # Get button states
        num_buttons = joystick.get_numbuttons()
        button_states = {i: joystick.get_button(i) for i in range(num_buttons)}
        
        # Get joystick axes
        num_axes = joystick.get_numaxes()
        axes_values = {i: joystick.get_axis(i) for i in range(num_axes)}
        
        # Get hat (D-pad) values
        num_hats = joystick.get_numhats()
        hat_values = {i: joystick.get_hat(i) for i in range(num_hats)}
        
        # Display button states
        y_offset = 70
        text = font.render("Button States:", True, BLACK)
        screen.blit(text, (20, y_offset))
        y_offset += 40
        
        for i in range(min(num_buttons, 16)):
            button_name = button_mapping.get(i, f"Button {i}")
            state = "Pressed" if button_states.get(i, 0) else "Released"
            text = font.render(f"{button_name}: {state}", True, BLACK)
            screen.blit(text, (20, y_offset))
            y_offset += 30
            if y_offset > HEIGHT - 100:
                break
        
        # Display joystick axes
        y_offset = 70
        text = font.render("Joystick Axes:", True, BLACK)
        screen.blit(text, (300, y_offset))
        y_offset += 40
        
        axis_names = ["Left X", "Left Y", "Right X", "Right Y", "ZL", "ZR"]
        for i in range(min(num_axes, 6)):
            axis_name = axis_names[i] if i < len(axis_names) else f"Axis {i}"
            value = axes_values.get(i, 0)
            text = font.render(f"{axis_name}: {value:.2f}", True, BLACK)
            screen.blit(text, (300, y_offset))
            y_offset += 30
        
        # Display hat (D-pad) values
        if num_hats > 0:
            y_offset += 20
            text = font.render("D-pad:", True, BLACK)
            screen.blit(text, (300, y_offset))
            y_offset += 40
            
            for i in range(num_hats):
                hat_x, hat_y = hat_values.get(i, (0, 0))
                
                # Convert hat values to direction
                direction = "Center"
                if hat_x == -1 and hat_y == 0:
                    direction = "Left"
                elif hat_x == 1 and hat_y == 0:
                    direction = "Right"
                elif hat_x == 0 and hat_y == 1:
                    direction = "Up"
                elif hat_x == 0 and hat_y == -1:
                    direction = "Down"
                elif hat_x == 1 and hat_y == 1:
                    direction = "Up-Right"
                elif hat_x == -1 and hat_y == 1:
                    direction = "Up-Left"
                elif hat_x == 1 and hat_y == -1:
                    direction = "Down-Right"
                elif hat_x == -1 and hat_y == -1:
                    direction = "Down-Left"
                
                text = font.render(f"Hat {i}: {direction} ({hat_x}, {hat_y})", True, BLACK)
                screen.blit(text, (300, y_offset))
                y_offset += 30
        
        # Update the display
        pygame.display.flip()
        
        # Cap the frame rate
        clock.tick(60)
    
    # Clean up
    pygame.quit()
    sys.exit()

if __name__ == "__main__":
    main()
```

## Troubleshooting

### Common Issues

1. **Controller not detected**
   - Ensure the controller is properly connected via USB or Bluetooth
   - Try disconnecting and reconnecting the controller
   - Check if the controller is recognized by your operating system
   - Try using a different USB port or cable

2. **Incorrect button mappings**
   - Button mappings can vary between operating systems and Pygame versions
   - Use the following code to print all button IDs when pressed:

     ```python
     for i in range(controller.get_numbuttons()):
         if controller.get_button(i):
             print(f"Button ID: {i}")
     ```

   - Update the `button_mapping` dictionary in your code to match your controller

3. **Joystick axes not working correctly**
   - Joystick axes can be mapped differently on different systems
   - Use the following code to print all axis values:

     ```python
     for i in range(controller.get_numaxes()):
         print(f"Axis {i}: {controller.get_axis(i):.2f}")
     ```

   - Adjust your code to use the correct axis IDs for your controller

4. **D-pad not working**
   - The D-pad might be represented as a hat or as buttons
   - Check if `joystick.get_numhats()` returns a value greater than 0
   - If not, the D-pad is likely mapped to buttons (typically IDs 11-14)

### Platform-Specific Considerations

#### Windows

- Windows typically recognizes the Nintendo Switch Pro Controller as a generic DirectInput device
- You may need to install additional drivers for better compatibility
- Consider using tools like Steam's controller configuration to improve compatibility

#### macOS

- macOS may require additional setup for Bluetooth connectivity
- Some buttons may be mapped differently compared to Windows
- Consider using third-party tools like Enjoyable to remap buttons

#### Linux

- Linux typically has good support for the Nintendo Switch Pro Controller
- You may need to install additional packages like `joystick` or `jstest-gtk` to test and configure the controller
- For Bluetooth connectivity, ensure you have the latest BlueZ packages installed

Remember that controller mappings can vary between systems, so always test your code on the target platform and adjust the mappings as needed.

