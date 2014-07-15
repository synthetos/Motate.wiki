![Motate Logo](wiki/images/Motate-Logo-1.png)

# What is Motate?

Motate is a bare-metal framework for multiple processor architectures. Motate is designed to be both easy-to-use (and thus easy to maintain) while at the same time being as high-performance as possible asross all supported architectures.

# What language is Motate?

Motate is a C++-based framework. However, we've been very careful to select *just the good parts* of C++, and leave out all that other stuff.

By *good parts* we mean the parts that allow more expressive code with less "wizardry," and the parts that make sense on a bare-metal embedded system. Every addition to the framework is scrutinized carefully to ensure that, when compiled *and optimized*, it will make the smallest and/or fastest code it possibly can.

We do this in two phases:

### Phase 1

We use the expressiveness of C++ (and increasingly C++11-specific extensions) to *help the compiler* to understand our intent and use of variables. For example, we want anything that is a hardware peripheral and is known at compile time to be a compile-time object, but since there are often many that are very similar (such as pins), we use template specialization to create an object that is the same interface to all objects of that template, but the registers and masks used for that specific one will be known and decided at compile time.

This allows for a extreme amount of compiler optimization, while still having readable and maintainable code. It also makes it much easier to port the code from architecture to architecture.

For example, to setup an input pin with a pullup and an output pin for an LED, then make the led one when a button is held down:

  ```c++
  Motate::InputPin<1> button {Motate::kPullup};
  Motate::OutputPin<2> led;
  
  void loop() {
    // Assuming the pin is a sinking the LED
    // and the button is active low:
    led = button;
    
    // Same thing:
    // if (button)
    //   led = true;
    // else
    //   led = false;
  }
  ```

This also allows what we call a **Mirage Data Type**. A Mirage Data Type has a documented common interface across supported architectures, which serves as the formal interface, but the implementation is designed as described above to "boil away" in the optimizer, leaving the bare minimum of code needed to accomplish the specific task requested -- many times a single operation to manipulate a processor register.

In the above example code, the creation of the button and led objects will generate code that runs at boot (before `main()`) to do whatever is necessary for the button and led objects to function on the platform being compiled for. This includes setting up IO registers, enabling clocks, setting up masks, etc. In the decompiled code you will likely find that the setup of those two pins will have been merged into just a few register manipulations. The read of the button and the set of the led will likely be only two or three machine instructions total.

### Phase 2

We compile then decompile the code and read the assembly. Many, many times we've been surprised at how the compiler finds optimizations and shortcuts that, had it been C or hand-written assembly would have made terrible and unmanagable code. When we find code that could have been better hand-written, we alter the way that we're "hinting" at the compiler to better allow it to optimize the output.

# What architectures are supported?

We plan on adding support for more architectures, but here are the ones we support now and the level of testing we've done:

Arch       | Subarch | Tool install | GPIO | PWM | ADC | Timers | UART | USB | SPI | I2C
:--        | :------ | :----------: | :--: | :-: | :-: | :----: | :--: | :-: | :-: | :-:
Atmel AVR  | Mega (various) |   no  |  yes | no [1](#1) | no [1](#1) | partial | no [1](#1) | no [1](#1) | yes [2](#2) | yes [2](#2)
Ateml AVR  | XMega192A3     |   no  |  yes | no [1](#1) | no [1](#1) | partial | no [1](#1) | no [1](#1) | yes [2](#2) | no [1](#1)

<a name="1">**1**</a> Not yet, but planned

<a name="2">**2**</a> Needs more testing
