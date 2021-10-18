## Previous Page

[Testing your Embedded Linux](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Embedded-Linux-on-DE1-SoC:-Testing-your-Embedded-Linux)

### Introduction

Now we are going to set up Eclipse to Cross Compile executable Software for our embedded Linux System.

### Eclipse

* _Open a terminal and type 'eclipse'_
* _Open the eclipse Marketplace and install Eclipse Embedded C/C++_

[[images/EmbeddedLinux/instantiateSystem/marketplace.png]]

* _Create a new Project "C Managed Build -> Executable/Hello World Arm C Project -> Arm Cross GCC_
* _Setup your toolchain_

[[images/EmbeddedLinux/instantiateSystem/toolchain.png]]

* _compile your "HelloWorld" and push it (via ssh) to your DE1-SoC_
* _execute the program by going to the location of "HelloWorld" (via terminal) and type `./HelloWorld`_
* _your terminal should print "Hello Arm World!"_

Source Code:

```
#include <stdio.h>

int main(void) {
    printf("Hello Arm World!" "\n");
    return 0;
}
```

## Next Page

[Accessing IO via lightweight HPS-to-FPGA bridge](https://github.com/NicolasSchuck/EmbeddedLinux_De1-SOC/wiki/Accessing-IO-via-lightweight-HPS-to-FPGA-bridge)