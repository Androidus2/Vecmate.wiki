This project was done with C++ and Qt as the main drivers. Also, we used Visual Studio's build system, so not something like CMake, which could've let us create some makefiles for testing.

The way we handled creating a testing system, is by making a second project inside our solution. Specifically, a Qt Test project, which, as the name implies, is made for testing. We had to link all of our original files here (both headers and source files). There were a lot of issues that we had to figure out, but, luckily, we did.

There is also a dedicated wiki page for [how to use the testing system](https://github.com/Androidus2/MDSProject/wiki/How-to-use-the-test-system). This page serves as a checkmark for the automated tests part in the development process list.

We are currently testing the following classes: StrokeItem, RasterItem, ClipboardItem and Layer. These serve as the foundational blocks for the actual drawing part and so we figured they would be the most important classes for testing, since something breaking here would break almost every aspect of our program.

The result of running the testing system is very large, but here is a screenshot:

![image](https://github.com/user-attachments/assets/e218edff-a778-4a80-83d7-66c536997629)

![image](https://github.com/user-attachments/assets/2737408c-e918-4748-adac-525a9ec0a2e9)

![image](https://github.com/user-attachments/assets/50468fa8-dd6b-47e5-b13e-1288a7df3a5a)
