# Plan

Add unit testing even though there isn't much to do.
Add continuous integration and a Docker Container if necessary. In terms of docker container I much prefer running the CMake. I will explore running the ubuntu and CMake environment in a container. First I have to fix my laptop which can't install Docker. 

# The design pattern 

We create two (or more) folders. One for code that it shared with the main project and one that will only contain unit tests. We create a separate build action that only accesses the shared code folder and the unit test folder. 

There should be some abstraction between HAL and the unit testable code 


# one point of confusion
In project properties C/C++ General\Paths and Symbols->Libraries(Tab) we add **gtest** and **gtest_main** (maybe gtestmock)

We don't link files or paths here.. we simply write **gtest** and **gtest_main** into the configuration prompt. 

The actual libraries are found in the development environment as libgtest.a, and libgtest_main.a 

The STM32CubeIDE will pick up the gtest/gtest.h when you properly build and install GoogleTest into the Cygwin/Msys environments. 

## Google Test Runner in Cube IDE ##

- Project
    - [Common] 
        - [src] 
        - testables.c
        - sine_proc.c
  
        - [inc] 
           - testables.h
           - wave_data.h
          - sine_proc.h  
    - CMakeList.txt

   - [Testing]
       - test_main.cpp
   - [UnitTest] 
       - [Common\src]
         - subdir.mk
       - [Testing]
         - subdir.mk
   - makefile
   - action.yml (used by Pipeline to install Google Test)
   - sources.mk

Todo: The challange here is building running from the command line. The tests will build and run successfully with the STMCubeIDE. 



## CMake using CMakeLists.Txt ##

This is an option I explored for running GoogleTest in the pipeline. There is a sample of this in GTestTemplate. 

### Folder Structure ### 

Project 
    - [Common] 
        - [src] 
        - testables.c
        - sine_proc.c
   - [inc] 
        - testables.h
        - wave_data.h
        - sine_proc.h  
        - CMakeList.txt
   - [Testing]
        - test_main.cpp
        - CMakeLIst.txt
   - [build] <-- output for the cmake commands
   - action.yml (used by Pipeline to install Google Test)
   - CMakeLIst.txt    
 

# References

These are similar implementations that use different development environments. 

## Uses Cygwin

https://kleinembedded.com/unit-testing-in-stm32cubeide-with-googletest/

## Uses msys
https://michael.kafarowski.com/blog/unit-testing-with-stm32cubeide/


## details adding c files and testing embedded code 

https://betterprogramming.pub/introduction-to-google-test-an-open-source-c-c-unit-testing-framework-ec517f4a22d2
