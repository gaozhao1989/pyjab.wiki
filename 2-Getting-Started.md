If you are new to pyjab, we have a few resources that can help you get up to speed right away.

pyjab is only support by [python](https://www.python.org).

pyjab supports automation of Java UI application through the use of [Java Access Bridge](https://docs.oracle.com/javase/accessbridge/2.0.2/toc.htm). 

Offcial description from Oracle:
> Java Access Bridge is a technology that exposes the Java Accessibility API in a Microsoft Windows DLL, enabling Java applications and applets that implement the Java Accessibility API to be visible to assistive technologies on Microsoft Windows systems. Java Accessibility API is part of Java Accessibility Utilities, which is a set of utility classes that help assistive technologies provide access to GUI toolkits that implement the Java Accessibility API.

pyjab also integrate screenshot utils which provide by [Pillow](https://github.com/python-pillow/Pillow), window, mouse and keyboard action by [pywin32](https://github.com/mhammond/pywin32).

The pyjab framework merge them through a user-facing interface that enables run automation with Java GUI.

pyjab setup is very easy from the setup of [pip](https://pip.pypa.io/en/stable/). To use pyjab in your automation project you need to install the python3(3.8+) and the required package which pyjab depends on(this will auto installed by pip).

Installing pyjab in with below steps:
1. Open your command line
2. Type with below command
```
pip install pyjab
```
After completing the setup, you can reference with the code snippet which shown at [Overview](https://github.com/gaozhao1989/pyjab/wiki/1-Overview) in this docs. Then head to the [pyjab](https://github.com/gaozhao1989/pyjab/wiki/3-pyjab) to learn more about pyjab.