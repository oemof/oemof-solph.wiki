Discussion result from #442 - not yet decided!

Implements the [REUSE initiative](https://reuse.software/#intro) from FSFE and adapts the examples of [REUSE Practices](https://reuse.software/practices/2.0/)

**Python files:**  

```python
# -*- coding: utf-8 -*-

"""
Some module text...

This file is part of project oemof. It's copyrighted by the contributors
recorded in the version control history of the file, available from its original
location https://github.com/oemof/oemof/file.py

SPDX-License-Identifier: GPL-3.0-or-later
"""
```

**SQL and other:**

```sql

/*
Some module text...

* This file is part of project oemof. It's copyrighted by the contributors
* recorded in the version control history of the file, available from
* its original location https://github.com/oemof/oemof/file.py
* 
* SPDX-License-Identifier: GPL-3.0-or-later
*/

my code....
```

---

Decision from the [oemof developer meeting - Berlin, December 6, 2016 #218](https://github.com/oemof/oemof/issues/218).

**Python files:**  

```python
""" This is the docstring for the example.py module.  Modules names should
have short, all-lowercase names.  The module name may have underscores if
this improves readability.
Every module should have a docstring at the very top of the file.  The
module's docstring may extend over multiple lines.  If your docstring does
extend over multiple lines, the closing three quotation marks must be on
a line by itself, preferably preceded by a blank line.
"""

__copyright__ = "Copyright oemof developer group"
__license__ = "GPLv3"
__author__ = "author1, author2"

import some_package

my code....
```

**SQL and other:**

```sql

/*
A description of the module (short but could be more than one line).
Modules names should have short, all-lowercase names. 
The module name may have underscores if this improves readability.

__copyright__ = "Copyright oemof developer group"
__license__ = "GPLv3"
__author__ = "author1, author2"
*/

my code....
```