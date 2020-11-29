Welcome to the QT-Tutorial-notes wiki!

# C++ Qt Programming

## Index
- [Hello World](https://github.com/SonicStrain/QT-Tutorial-notes/wiki/Notes#hello-world)
- [Qt GUI Application](https://github.com/SonicStrain/QT-Tutorial-notes/wiki/Notes#qt-gui-application)
  - [Signal and slots](https://github.com/SonicStrain/QT-Tutorial-notes/wiki/Notes#signal-and-slots)
- [Displaying Windows](https://github.com/SonicStrain/QT-Tutorial-notes/wiki/Notes#displaying-windows)
  - [forms](https://github.com/SonicStrain/QT-Tutorial-notes/wiki/Notes#forms)


***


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
It takes a sender which is a QObject * and generate a signal to send to the receiver which is another QObject * and the SLOT receives the signal.

`disconnect()` does the opposite of `connect()` i.e. to disconnect the signal slot mechanism.

```
disconnect(ui->horizontalSlider,SIGNAL(valueChanged(int)),
        ui->progressBar,SLOT(setValue(int)))
```

### Displaying Windows
- A **QAction** helps you to trigger an event.
- In the design panel, Create a menu Item and make an action. After that drag and drop it into the tool Bar.
- Right click on the action and **Go to slot..**
- after selecting the signal it will generate the code.

In the design panel drag and drop a **Plain Text Editor** and inside the _mainwindow.cpp_
```
setCentralWidget(ui->plainTextEdit);
```
It will help to take the majority of space.


##### Forms
right click on **Forms**  select **Qt** and select **Qt Designer Form Class** .
In the design panel design the form.
To show this:
- **_Modal_** : can not interact with other windows
  - ```
    void MainWindow::on_actionNew_Window_triggered()
    {
         MyDialog mDiaog;
         mDialog.setModal(true);
         mDilog.exec();
    }
    ```
- **_Modaless_** : can interact with multiple windows
  - In _mainwindow.h_ `#include "mydialog.h"` and create a `private:` object pointer `MyDialog *mDialog`.
  - In _mainwindow.cpp_
    ```
    void MainWindow::on_actionNew_Window_triggered()
    {
         mDialog = new MyDialog(this);
         mDialog->show();
    }
    ```






