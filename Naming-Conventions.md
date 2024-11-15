# Custom Naming Conventions
Apart from the JavaScript/TypeScript naming conventions, there are some others I'd like to note so that we follow a pretty uniform naming scheme.

## Folder Structure and Naming

app
 |\
 |---> [route-name] (For pages and API)\
 |---> components\
 |xxxxxxxxx|\
 |xxxxxxxxx---------> [ComponentName] (PascalCase) -> Function should also be like this.\
 |xxxxxxxxx---------> [NestedFolders] -> Should follow the same naming scheme\
 |\
 |---> utils -> For common functions/classes\
 xxxxxxxx|\
 xxxxxxxx|----> [ClassName] (PascalCase) -> Functions or Classes inside should also be like this.