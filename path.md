# Path
* Provides utilities for working with files and directories path.
* **const path = require('path');**

### path.basename(path[,ext]) 
* returns last portion of the path
```
path.basename('foo/bar/baz/asd/fgh/xyz.html') -> xyz.html
path.basename('foo/bar/baz/asd/fgh/xyz.html', '.html') -> xyz
```

### path.dirname(path)

### path.extname(path)

### path.isAbsolute(path)

### path.join([...paths])

### path.normalize(path)
```
path.normalize('/foo/bar//baz/asdf/quux/..'); // Returns: '/foo/bar/baz/asdf'
```

### path.relative(from, to)

### path.resolve([...paths])

### 