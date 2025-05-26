# Test system

There is now a test system in place so we can do unit testing. Here are some steps regarding how to use it or add new tests:

1. Make sure you have the commit for the test system and its fix
2. In Visual Studio, there will now be 2 projects inside the solution. The default is QtPaintTest, as it was before, and running the usual way will build and run that one.
3. To run the Tester project, right click it, go to "Debug" and press "Start new instance"
![image](https://github.com/user-attachments/assets/d336e5f8-9b80-4341-864b-87d441eb07e0)
4. To make a new test, either add a new header and source file in the respective folders following the naming convention ("tst_" + the name of the class which is being tested) or open the existing files
5. Add the testing code (see the examples Tester.h, Tester.cpp, tst_StrokeItem.h, tst_StrokeItem.cpp)
6. Modify main.cpp to also run the tests (see the examples for Tester and tst_StrokeItem)
7. Running the tests for the first time will take a bit longer, since it needs to generate some moc files
8. Once ran, you will see a console with some logs and at the end how many tests pass and how many fail. We will want all tests to pass.
![image](https://github.com/user-attachments/assets/8b28b636-2c3b-4a58-be24-66a82e332827)
