*Q: How do I get the code?*

A: To download code from GitHub, open a terminal window, `cd` to the directory you want to clone
the code into, and enter the following line (without the '$'):

    $ git clone https://github.com/joshwilsonvu/AudioScript.git

Alternatively, click the `Clone or Download` button on the code page, select `Download ZIP`,
and select the directory you want to download the code into.

---
*Q: How can I build and run the code?*

A: AudioScript is made with Qt, and uses Qt library and a Qt automated build tool called qmake.
Until I have provided a convenient way to build code, I recommend installing Qt Creator
with the Qt libraries [here](https://www1.qt.io/download-open-source/). Once you have cloned
AudioScript to a directory of your choice, open it in Qt Creator by choosing `File -> Open File
or Project... -> \<your directory\>/AudioScript.pro`.

Once the project is open, simply select `Build -> Run` or the green Run button in the bottom left corner.