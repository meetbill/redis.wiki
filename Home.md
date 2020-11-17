Welcome to the redis wiki!
```
6.0.9
```
> error: unknown type name 'aeEventLoop'
```
代码中添加

#include "ae.h"
#include "zmalloc.h"
```
