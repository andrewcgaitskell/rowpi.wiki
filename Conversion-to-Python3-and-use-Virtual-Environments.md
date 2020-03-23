Converted my code that was using pyrow for Python 2.7 to use Python 3.6

Found the following, kindly created by droogmic

https://github.com/droogmic/Py3Row

Copied and pasted files across.

Made sure my naming conventions were the same, no 3's in the filenames or paths.

The Erg class had changed name

The get_force_plot had been changed to get_forceplot

I also wanted to use Virtual Environments as I will be using the pi to serve other Flask Apps.

The venv version complained when trying to access the usb core library.

Luckily found the following at it worked.

https://stackoverflow.com/questions/53125118/why-is-python-pyusb-usb-core-access-denied-due-to-permissions-and-why-wont-the