Welcome to the QT-Tutorial-notes wiki!

# C++ Qt Programming

### Hello World
- go to **File > New** and then choose the _QT Console Application_ template.
- Now configure your project.

In the _main.cpp_ file include the **QDebug** header file.
```
#include<QDebug>
```
Inside the main function call the **qDebug()** function.
```
qDebug() << "Hello World";
```
alternatively you can declare a **QString** and assign **"Hello World"** to it.
```
QString mStr = "Hello World";
qDebug() << mStr;
```

### Qt GUI Application
This time create a _QT GUI Application_ from **File > New**

The _main.cpp_ GUI application is similar to the console application except this one has these extra lines
```
MainWindow w;
w.show();
```
this generates the `class MainWindow;`

