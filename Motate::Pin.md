![Motate Logo](images/Motate-Logo-1.png)

#`Motate::Pin`

To manipulate GPIO (General-Purpose Input/Output) pins, you need the `Motate::Pin` module.

## Header

To use `Motate::Pin` objects include the `MotatePins.h` header.

```c++
#include "MotatePins.h"
```

As with all Motate top-level headers, that header will locate the correct header for the curent platform, as long as it is supported.

## `Motate::Pin` interface

```c++
Motate::Pin<_pin_number_> _pin_name_ {_PinMode_, _PinOptions_};
```

