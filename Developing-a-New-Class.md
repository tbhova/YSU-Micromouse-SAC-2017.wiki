***This assumes that you are creating a class and not a header or file with functions only***

# Create Header and Cpp Source Files

### 1. Add a Class to src project
These will be in the **src** sub-project
Click the button shown below

![add new class](https://raw.githubusercontent.com/wiki/tbhova/YSU-Micromouse-SAC-2017/qtAddNew.png)

### 2. Select C++ Class
It should be the default option after selecting add new 

### 3. Fill in Class Name
Make it something descriptive like **Maze** or **Encoder**

Click Next then Finish

## Look at your new files
You should now have **myClassName.h** and **myClassName.cpp** files. This is where your code goes.




# Create Unit Test Files

### Add unit tests to the Test Project

Do this in the same way we added a class above, but now right click on:

tests -> auto -> micromouse

Select **Add New...**


![add new class](https://raw.githubusercontent.com/wiki/tbhova/YSU-Micromouse-SAC-2017/addGoogleTest.png)

### Choose C++ Header File

### Name your file
Call it something like **MazeTest** or **NavigatorTest**

### Include your Google Test Libraries and Your Class

We will need to include both the .h and .cpp files of your class.

**Important: Including cpp files is bad practice, but also commonplace with C++ test suites**

```c++

\#include <gtest/gtest.h>

\#include <gmock/gmock-matchers.h>


\#include "../../src/src/myclass.h"

\#include "../../src/src/myclass.cpp"
``` 


## Begin Writing Code

I recommend writing a test first that fails, coding until the test passes, and repeating.

This is known as Test Driven Development (Google is your friend here).