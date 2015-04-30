
**Intro**

Ever wonder what C functions for every line Python code you have? Well wonder no more, Aron's digging through the source code.

***Importing***

In Python:
```python
from kalite.local_settings import INSTALLED_APPS
```
In C, these functions get called:
```C
PyObject_SetAttrString
PyObject_SetAttr
PyTypeObject *tp, tp->setattro
```
`setattro` is usually set to `PyObject_GenericSetAttr` unless overriden, so the following Python C functions will be called:
```C
PyObject_GenericSetAttr
_PyObject_GenericSetAttrWithDict
```
If your object has a `__dict__` attribute, it will call `PyDict_SetItem` or `PyDict_DelItem` (if `value == NULL`). If it's a data descriptor (has a `__get__` and `__set__` function attribute), it will call `f`, a `descrsetfunc`:

```C
descr = _PyType_Lookup(tp, name) // tp is the type of the object we're setting the attribute
f = descr->ob_type->tp_descr_set
f(descr, obj, value)
```
