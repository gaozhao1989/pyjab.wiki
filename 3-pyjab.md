pyjab drives a Java GUI through [Java Access Bridge API](https://docs.oracle.com/javase/accessbridge/2.0.2/api.htm). learn more about it.
***
* [Java Access Bridge](https://github.com/gaozhao1989/pyjab/wiki/3-pyjab/#java-access-bridge)
* [Locating elements](https://github.com/gaozhao1989/pyjab/wiki/3-pyjab/#locating-one-element)
* [JABElement](https://github.com/gaozhao1989/pyjab/wiki/3-pyjab/#jabelement)
* [Win32 API](https://github.com/gaozhao1989/pyjab/wiki/3-pyjab/#win32-api)
***

# Java Access Bridge
The Official description from Oracle:
>Java Access Bridge is a technology that exposes the Java Accessibility API in a Microsoft Windows DLL, enabling Java applications and applets that implement the Java Accessibility API to be visible to assistive technologies on Microsoft Windows systems. Java Accessibility API is part of Java Accessibility Utilities, which is a set of utility classes that help assistive technologies provide access to GUI toolkits that implement the Java Accessibility API.

>In order for existing assistive technologies available on Microsoft Windows systems to provide access to Java applications, they need some way to communicate with Java Accessibility Utilities. Java Access Bridge supports this communication.

>An assistive technology application running on Microsoft Windows (for example a screen reader) communicates with Java Access Bridge DLLs, which in turn communicates with the Java Virtual Machine through Java Access Bridge Java libraries. These Java libraries communicate with Java Accessibility Utilities. Java Accessibility Utilities collects information about what is happening in the Java application, which it forwards to the screen reader through Java Access Bridge.

pyjab use Java Access Bridge technology to simulate user action like: click, select, input, etc. implement automation on Java application.

# Locating one element
## Locating one element 

One of the most fundamental techniques to learn when using JABDriver is how to find elements on the page. JABDriver offers a number of built-in selector types, amongst them finding an element by its NAME attribute:
```
driver.find_element(By.NAME, "cancel")
```
As seen in the example, locating elements in JABDriver is done on the JABDriver instance object. The findElement(By) method returns another fundamental object type, the JABElement.

JABDriver represents the Java application window
JABElement represents a particular DOM node (a control, e.g. a button or input field, etc.)
Once you have a reference to a jab element that’s been “found”, you can narrow the scope of your search by using the same call on that object instance:
```
frame_main = driver.find_element(By.NAME, "main")
cancel_btn = frame_main.find_elements_by_name("cancel")
```
You can do this because both the JABDriver and JABbElement types implement the AccessibleContext interface.

Consequently, the By interface used above also supports a number of additional locator strategies. A nested lookup might not be the most effective cheese location strategy since it requires two separate commands to be issued to the Java application; first searching the tree for an element with NAME “ main”, then a search for “ cancel” in a narrowed context.

## Locating multiple elements
It is possible that the document we are working with may turn out to have an ordered list of the item we like the best:
```
list
|
|-list item[name="item1"]
|-list item[name="item2"]
|-list item[name="item3"]
|-...
```
Since more item is undisputably better, and it would be cumbersome to have to retrieve each of the items individually, a superior technique for retrieving item is to make use of the pluralized version find_elements(By). This method returns a collection of jabelements. If only one element is found, it will still return a collection (of one element). If no element matches the locator, an empty list will be returned.
```
list_items = driver.find_elements_by_role("list item")
```

## Element selection strategies
There are eight different built-in element location strategies in JABDriver:
| Locator | Description |
|---------|-------------|
| name | Locates element whose NAME attribute matches the search value |
| role | Locates element whose ROLE_EN_US attribute matches the search value |
| states | Locates element whose STATES_EN_US attribute matches the search value |
| object_depth | Locates element whose OBJECT_DEPTH attribute matches the search value |
| children_count | Locates element whose CHILDREN_COUNT attribute matches the search value |
| index_in_parent | Locates element whose INDEX_IN_PARENT attribute matches the search value |
| xpath | Locates elements matching an XPATH expression |

# JABElement
JABElement represents a tree element. JABElements can be found by searching from the document root using a JABDriver instance, or by searching under another JABElement.

JABDriver API provides built-in methods to find the JABElements which are based on different properties like name, role, states, object_depth, children_count, children_count, index_in_parent and xpath.

## Find Element
It is used to find an element and returns a first matching single JABElement reference, that can be used for future element actions
```
from pyjab.jabdriver import JABDriver

driver = JABDriver("java app window title")

# Find a JABElement button by element name "Login"
login_btn = driver.find_element(By.NAME, "Login")
```

## Find Elements 
Similar to ‘find_element’, but returns a list of matching JABElement. To use a particular JABElement from the list, you need to loop over the list of elements to perform action on selected element.
```
from pyjab.jabdriver import JABDriver

driver = JABDriver("java app window title")

# Find all elements by element role "push button"
btns = driver.find_elements(By.ROLE, "push button")
```

## Request Focus
Request focus for a JABElement.
```
from pyjab.jabdriver import JABDriver

driver = JABDriver("java app window title")

driver.find_element(By.NAME, "Login").request_focus()
```

## User Actions
Simulates user action to JABElement. Kindly remind we also provide win32 api to interact with JABEelement which like use mouse and keyboard event. If you meet problem with JAB internal func, try set parameter "simulate" to True in these functions.
```
from pyjab.jabdriver import JABDriver

driver = JABDriver("java app window title")

# click action
driver.find_element(By.NAME, "Login").click()

# clear text for a field
driver.find_element(By.NAME, "Login").clear()

# scroll a scroll bar to top or bottom
driver.find_element(By.ROLE, "scroll bar").scroll()

# slide a slider to top or bottom
driver.find_element(By.ROLE, "slider").slider()

# select a item from selector
driver.find_element(By.NAME, "selector").select("item2")

# expand a tree
driver.find_element(By.ROLE, "tree").expand()

# send text to a text field
driver.find_element(By.NAME, "Login").send_text("text to input")
```

## States checking
Returns whether the JABElement is contains a specific states or not.
```
from pyjab.jabdriver import JABDriver

driver = JABDriver("java app window title")

element = driver.find_element(By.NAME, "Login")

# is checked
element.is_checked()

# is enabled 
element.is_enabled()

# is visible
element.is_visible()

# is showing
element.is_showing()

# is selected
element.is_selected()

# is editable
element.is_editable()
```

# Win32 API
pyjab involved [pywin32](https://github.com/mhammond/pywin32) to support Windows APIs to control to application.

## Keyboard Action
Simulate keyboard type for specific text.
```
Win32utils()._send_keys("abc")
```

## Mouse Action
Simulate mouse click event.
```
# need specific position of x and y on screen
Win32utils()._click_mouse(x=1,y=1)
```

## Clipboard
Use system clipboard. A common usage scenario is input none ascii characters.
```
# get text from clipboard
Win32utils()._get_clipboard()

# set text to clipboard
Win32utils()._set_clipboard("abc")

# empty current clipboard
Win32utils()._empty_clipboard()
```