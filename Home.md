![Motate Logo](wiki/images/Motate-Logo-1.png)

# What is Motate?

Motate is a bare-metal framework for multiple processor architectures. Motate is designed to be both easy-to-use (and thus easy to maintain) while at the same time being as high-performance as possible asross all supported architectures.

# What language is Motate

Motate is a C++-based framework. We've been very careful to select *just the good parts* of C++, and leave out all the other stuff.

By *good parts* we mean the parts that allow more expressive code with less "wizardry," and the parts that make sense on an bare-metal embedded system. Every addition to the framework is scrutinized carefully to ensure that, when compiled *and optimized*, it will make the smallest and/or fastest code it can.

We do this in two phases:

  1. We use the expressiveness of C++ (and increasingly C++11-specific extensions) to *help the compiler* to understand our intent and use of variables. For example, we want anything that is a hardware peripheral and is known at compile time to be a compile-time object, but since there are often many that are very similar (such as pins), we use template specialization to create an object that is the same interface to all objects of that template, but the registers and masks used for that specific one will be known and decided at compile time.
  
  This allows for a extreme amount of compiler optimization, while still having readable and maintainable code. It also makes it much easier to port the code from architecture to architecture.
    
  This also allows what we call a **Mirage Data Type**. A Mirage Data Type has a documented common interface across supported architectures, which serves as the formal interface, but the implementation is designed as described above to "boil away" in the optimizer, leaving the bare minimum of code needed to accomplish the specific task requested -- many times a single operation to manipulate a processor register.
  
  2. We compile then decompile the code and read the assembly. Many, many times we've been surprised at how the compiler finds optimizations and shortcuts that, had it been C or hand-written assembly would have made terrible and unmanagable code. When we find code that could have been better hand-written, we alter the way that we're "hinting" at the compiler to better allow it to optimize the output.
  
    ```c++
    #include "MotatePins.h"
    #include "MotateTimers.h"
    #include "MotateUART.h"

    // Create an output pin on kLED1_PinNumber
    Motate::OutputPin<kLED1_PinNumber> led1_pin;

    // This creates an 8N1, 115200-baud serial connection
    Motate::BufferedUART<> serialPort {115200};

    void setup() {
      // Initialize the pin to 1, or high.
      led1_pin = 1;
    }

    void loop() {
      // Flip the output from high ->low, or low -> high
      led1_pin.toggle();

      // Tell the world (or who ever is listening on the serial connection) about it:
      serialPort.write("Awesome Project -- it toggles an LED then writes over the UART about it!\n");

      // Pause for 1/4 second -- 1 second == 1000
      delay(250);
    }
    ```
