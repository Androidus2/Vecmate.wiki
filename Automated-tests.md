This project was done with C++ and Qt as the main drivers. Also, we used Visual Studio's build system, so not something like CMake, which could've let us create some makefiles for testing.

The way we handled creating a testing system, is by making a second project inside our solution. Specifically, a Qt Test project, which, as the name implies, is made for testing. We had to link all of our original files here (both headers and source files). There were a lot of issues that we had to figure out, but, luckily, we did.

There is also a dedicated wiki page for [how to use the testing system](https://github.com/Androidus2/MDSProject/wiki/How-to-use-the-test-system). This page serves as a checkmark for the automated tests part in the development process list.

We are currently testing the following classes: StrokeItem. TO BE IMPROVED

The result of running the testing system is very large, but here is a screenshot:

TO BE ADDED