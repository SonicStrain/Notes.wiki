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
this generates the `class MainWindow;` inside the `namespace Ui` in _mainwindow.h_ file.
- Inside the class definition there is a macro `Q_OBJECT`.
- Everything in QT is a QOBJECT

In _mainwindow.cpp_ , the `ui->setupUi(this)` creates user interface.
Inside the _mainwindow.ui_ create a _pushButton_ i.e. drag and drop it in the Design panel.
The **ui** pointer holds a reference to the _pushButton_ and in the _mainwindow.cpp_ you can use it like this
```
ui->pushButton->setText("Close")
```
If you hover over you can see **F1** and press it to go to the help file for **QPushButton**

Go to the Design Mode > **Edit Signal and Slots** and connect the button to the form and configure it to `clicked()` and `closed()`. Now build and run the GUI app. If you press the button it will close the form.


#### Signal and Slots
`connect()` is used to connect the signal-slot path. e.g.
```
connect(ui->horizontalSlider,SIGNAL(valueChanged(int)),
        ui->progressBar,SLOT(setValue(int)))
```
It takes a sender which is a QObject * and generates a signal to send to the receiver which is another QObject * and the SLOT receives the signal.


