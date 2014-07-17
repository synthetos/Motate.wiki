![Motate Logo](images/Motate-Logo-1.png)

#`Motate::Pin`

To manipulate GPIO (General-Purpose Input/Output) pins, you need the `Motate::Pin` module.

## Header

To use `Motate::Pin` objects include the `MotatePins.h` header.

## Example

  ```c++
  #include "MotatePins.h"
  
  Motate::Pin<9> led1 {kOutput};
  Motate::Pin<10> led2 {kOutput};
  Motate::Pin<11> button {kInput, kPullUp};

  void loop() {
    if (button) {
      led1 = true;
      led2 = false;
    } else {
      led1 = false;
      led2 = true;
    }
  }

  ```

As with all Motate top-level headers, that header will locate the correct header for the curent platform, as long as it is supported.

## `Motate::Pin` interface

`Motate::Pin<`_`N`_`>` is a _type_ in C++, like `int` and `char`. `Motate::Pin<0>` and `Motate::Pin<1>` are distinct types, and you can not cast from one `Motate::Pin<`_`N`_`>` type to another.

The full interface to create a `Motate::Pin<`_`N`_`>` object, which should **always** be considered to be a global:

`Motate::Pin<`_`pin_number`_`>  `_`pin_name`_`  {`**`PinMode`**`, `**`PinOptions`**`};`

**`PinMode`** and **`PinOptions`** are optional.

If `PinMode` is either missing or `kUnchanged` then the pin registers will *not* be setup. They can, however, be setup at runtime with a call to `pin_name.setMode(`**`PinMode`**`)` with the same options.

### `PinMode` constants

The `PinMode` constants that can be used during pin initilization or the `setMode(`**`PinMode`**`)` method are as follows:

  - `kUnchanged` - Do not change the regiseters of the pin during initilization. Useful for creating an alias object of a pin that may have already been created elsewhere.
  - `kOutput` - The pin will be set up as an output. Any clocks or peripheral switches that are no longer needed when the pin goes from Input to Output will be disabled automatically.
  - `kInput` - The pin will be set up as an input. Any clocks or peripheral switches that need to be enabled for input will be enabled.

### `PinOptions` constants

The `PinOptions` constants that can be used as bit masks during pin initilization or the `setOptions(`**`PinOptions`**`)` method are as follows:

  - `kNormal` - Do not change anything.
  - `kTotem` - An alias of `kNormal`.
  - `kPullUp` - Enable the pull-up resister of the pin (if available). If the pin doesn't have a pull-up, there will be no indication of it.

### `PinInterruptOptions` constants

The `PinInterruptOptions` constants that can be used as bit masks to the `setInterrupts(`**`PinInterruptOptions`**`)` (for pins that support it) are as follows:

  - `kPinInterruptsOff` - Disable interrupts on this pin.
  - `kPinInterruptOnChange` - Enable interrupts on pin level changes.
  - `kPinInterruptOnRisingEdge` - Enable interrupts on low-to-high level.
  - `kPinInterruptOnFallingEdge` - Enable interrupts on high-to-low level.
  - `kPinInterruptOnLowLevel` - Enable interrupts on a low-level of the pin.
    - **Warning:** This interrupt will continue to fire as long as it is enabled and the pin has a low level, effectively preventing the processor from running other code.
  - `kPinInterruptOnHighLevel` - Enable interrupts on a high-level of the pin.
    - **Warning:** This interrupt will continue to fire as long as it is enabled and the pin has a high level, effectively preventing the processor from running other code.

## `Motate::InputPin` interface
