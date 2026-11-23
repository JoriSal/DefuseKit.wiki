# On the Subject of Buttons

*It looks straightforward, just a single button waiting to be pressed. That's where the trouble bounces into view.*

## Setup
Include the `Button.hpp` library and create a `Button` instance for your input pin.
```c++
#include <Button.hpp>

Button btn(7);

void setup()
{
    btn.begin();
}

void loop()
{
    btn.update();
}
```

> Avoid pins `0-5` as they are reserved by `Module.hpp`.

### Debounce and active level
You can override the debounce duration in milliseconds (default is `50ms`), and the active level (default is active-`LOW`).
```c++
// pin 7, 30ms debounce, active-high
Button btn(7, 30, HIGH);
```

### Triggers
You can assign function pointers (or lambdas) to `onPressed` and `onReleased`,
causing them to execute on the corresponding event.

```c++
void handleOnPressed()
{
    // Triggered once the button is pressed
}

void setup()
{
    btn.begin();
    
    btn.onPressed = handleOnPressed; // Function pointer example
    
    btn.onReleased = []() // Lambda example
    {
        // Triggered once the button is released
    };
}
    
void loop()
{
    btn.update();
}

```

### State & Timing
You can inspect the current debounced button state and times at any point.

Example:
```c++
if (btn.down()) // Returns true if button is pressed.
{
    uint32_t heldDuration = btn.heldTime(); // How long is the button pressed down
    uint32_t pressedAt = btn.pressTime(); // Time of last press
}
```
> heldTime() keeps counting from the last press time, even after release until the next press.
