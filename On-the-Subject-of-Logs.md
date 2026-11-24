*Every module is debugged faster when you report its status to the console.
Some developers attempt to do this by sending values through Serial.
Those developers are no longer with the company.*

## Logging
Due to the nature of this project,
you can't use `Serial` to log the normal way.
Instead, the `Module.hpp` has this function meant to partially replace that.
```c++
Module.log(uint8_t val, uint8_t index);

/*
    val   - Value to log (0-255)
    index - Log index (0-255);
            Writing to the same index overwrites the previous value
*/
```
> [!NOTE]
> It is recommended to remove all uses of `Module.log()` from your final version, as it is for testing only.

### Logging a value
To quickly log a single value ranging `0-255`, you can simply use `Module.log(uint8_t);`

Example:
```c++
uint8_t buttonColour = 21;

Module.log(buttonColour);
```

Serial Monitor:
```
--- Slot: 3 - ID: 15 ---
0 | 21
```

> [!IMPORTANT]
> This way all logs overwrite themselves, because all are writing into the same index (`0`).

### Logging multiple values
To log multiple values, you can simply set the index
of the log to `0-255`.

Example:

```c++
uint8_t buttonColour = 21;
uint8_t buttonText = 187;

Module.log(buttonColour, 0);
Module.log(buttonText, 1);
```

Serial Monitor:
```
--- Slot: 3 - ID: 15 ---
0 | 21
1 | 187
```

> [!TIP]
> To make your sketches easier to read, we recommend using `const` variables, or a custom Log `enum`.

```c++
enum Log : uint8_t
{
    COLOUR = 0,
    TEXT = 1
};

uint8_t buttonColour = 21;
uint8_t buttonText = 187;

Module.log(buttonColour, Log::COLOUR);
Module.log(buttonText, Log::TEXT);
```

## Errors
If it's possible for your module to reach invalid states,
such as during its setup phase, or simply critically bugging out during gameplay,
you can force the game to end and display an error message by using this:

```c++
Module.error(uint8_t errorCode);

// errorCode - Error code (1-255)
```

### Throwing an error
To throw an error, simply pass in the error code you wish into the function.
This error code has to be `1-255`.
`0` is interpreted as `NO_ERROR`.

Example:
```c++
Module.error(5);
```

Result:
```
Stops main game loop, and displays on the timer:

03:05 // Slot 3, error code 5
```

Serial Monitor:
```
--- Slot: 3 - ID: 15 ---
ERROR THROWN: 5
```

> [!TIP]
> To make your sketches easier to read, we recommend using `const` variables, or a custom Error `enum`.

```c++
enum Error : uint8_t
{
    NO_ERROR = 0, // IMPORTANT!
    DISPLAY_DISCONNECT = 1
};

Module.error(Error::DISPLAY_DISCONNECT);
```