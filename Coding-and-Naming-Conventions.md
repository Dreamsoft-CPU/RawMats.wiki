# Custom Naming Conventions
Apart from the JavaScript/TypeScript naming conventions, there are some others I'd like to note so that we follow a pretty uniform naming scheme.

## Folder Structure and Naming

app\
x|\
x|---> [route-name] (For pages and API)\
x|---> components\
x|xxxxxxxxx|\
x|xxxxxxxxx|---------> [ComponentName] (PascalCase) -> Function should also be like this.\
x|xxxxxxxxx|---------> [NestedFolders] -> Should follow the same naming scheme\
x|\
x|---> utils -> For common functions/classes\
xxxxxxxxx|\
xxxxxxxxx|----> [ClassName] (PascalCase) -> Functions or Classes inside should also be like this.

## App Folder Coding Conventions
### Function Declaration
- We prefer to use the arrow function over the usual function declaration\
**const function = () => {}**