## Lazy-Loading
This wiki page will tell you how to implement lazy-loading into your Next.js components!
### What is lazy loading?
Lazy-loading is a dynamic type of loading, where elements are only loaded when they are shown on screen. This saves a lot of resources, especially in this project where we are implementing different components based on screen size.

## Implementation
Here are some code bits with some explanation on implementing lazy-loading

First, we import our components into our page, in our example, this is the login page.
```ts
const DesktopLogin = dynamic(() => import("@/components/login/DesktopLogin"), {
  loading: () => <p>Loading desktop login...</p>,
  ssr: true,
});

const MobileLogin = dynamic(() => import("@/components/login/MobileLogin"), {
  loading: () => <p>Loading mobile login...</p>,
  ssr: true,
});
```

Then we make sure we import Suspense from React.
```ts
import { Suspense } from "react"; // This line is on top

const LoginPage = () => {
  return (
    <div className="w-full min-h-screen flex items-center justify-center">
      <Suspense fallback={<div>Loading...</div>}>
        <div className="hidden md:flex w-full h-screen items-center justify-center">
          <DesktopLogin />
        </div>
        <div className="md:hidden w-full h-screen">
          <MobileLogin />
        </div>
      </Suspense>
    </div>
  );
};
```
The suspense element is where we are actually putting our dynamic components. We can change the way we actually load, for example, we put a custom throbber (Yes, that is what the spinning thing is actually called).

And there you have it! A simple implementation of lazy-loading.