# Plan

Add unit testing even though there isn't much to do.
Add continuous integration and a Docker Container as well. 

# The design pattern 

We create two (or more) folders. One for code that it shared with the main project and one that will only contain unit tests. We create a separate build action that only accesses the shared code folder and the unit test folder. 

There should be some abstraction between HAL and the unit testable code 


# one point of confusion
In project properties C/C++ General\Paths and Symbols->Libraries(Tab) we add **gtest** and **gtest_main** (maybe gtestmock)

We don't link files or paths here.. we simply write **gtest** and **gtest_main** into the configuration prompt. 

The actual libraries are found in the development environment as libgtest.a, and libgtest_main.a 

The STM32CubeIDE will pick up the gtest/gtest.h when you properly build and install GoogleTest into the Cygwin/Msys environments. 


# References

These are similar implementations that use different development environments. 

## Uses Cygwin

https://kleinembedded.com/unit-testing-in-stm32cubeide-with-googletest/

## Uses msys
https://michael.kafarowski.com/blog/unit-testing-with-stm32cubeide/


## details adding c files and testing embedded code 

https://betterprogramming.pub/introduction-to-google-test-an-open-source-c-c-unit-testing-framework-ec517f4a22d2
