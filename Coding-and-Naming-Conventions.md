# Custom Naming Conventions
Apart from the JavaScript/TypeScript naming conventions, there are some others I'd like to note so that we follow a pretty uniform naming scheme.

## Folder Structure and Naming

```graphql
./src/app 
  ├─ app/[route-name] - # This is for APIs and Pages
  ├─ app/components
  │  ├─ [NestedFolders] - #  Global CSS styles
  │  └─ [ComponentName] - # We follow the PascalCase format
  └─ app/utils - # Functions or Classes inside should also be like this.
     └─ [ClassName] - # We follow the PascalCase format as well for this
```

## App Folder Coding Conventions
### Function Declaration
> [!NOTE]  
> We prefer arrow functions over the usual function declaration
```ts
const functionName = () => {}
```