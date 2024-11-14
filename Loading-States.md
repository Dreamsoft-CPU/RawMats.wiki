# Handling Loading States
This page is aimed at setting a format for loading states in our code.

### What is a loading state?
When you submit the form, you usually have to wait for a reply. While you are waiting, a loader would be present. That phase is the loading state.

### VERY IMPORTANT: Why do we need loading states?
This is to let the end user know that the site is still loading, without a loading state, users can sometimes assume that is frozen, that is the purpose of a loading state.

### Throbbers
We have created a loading circle (called a Throbber) and I have already separated it into a few components. Please do add some if you need. I currently have a loader in the design of a "Snake Loader"

## Using Loading States
In this example, the mobile view is still loading.
```ts
const LoadingModal = ({message = "Loading, sit tight!"}) => {
  return (
    <div className={`h-full w-full bg-rawmats-neutral-700 bg-opacity-50 flex flex-col gap-2 items-center justify-center absolute top-1/2 left-1/2 transform -translate-x-1/2 -translate-y-1/2 `}>
        <div>
        <SnakeLoader size={50} strokeWidth={4} />
        </div>
        <div>
            <p className="text-rawmats-primary-700 font-bold">{message}</p>
        </div>
    </div>
  )
}
```
This absolutely positioned modal will have a gray background in low opacity with a message. It is aimed at telling the end users that the view is still loading.

Using it in the website usually is a client-side process. Loaders are already in "use-client" mode.
```ts
const onSubmit = async (data: FormData) => {
    setIsLoading(true);
    try {
      const formData = new FormData();
      formData.append("email", data.email);
      formData.append("password", data.password);
      const result = await login(formData);
      if (result.error) {
        setError(result.error);
        setTimeout(() => {
          setError(null);
        }, 5000);
      }
    } catch (error) {
      if (error instanceof Error) {
        router.push(`/error?message=${encodeURIComponent(error.message)}&code=${encodeURIComponent("500")}`);
      } else {
        router.push(`/error?message=${encodeURIComponent("An unexpected error occurred")}&code=${encodeURIComponent("500")}`);
      }
    } finally {
      setIsLoading(false);
    }
  };
```
In this function, I am setting the loading to true when the form is submitted, the result is this cool loader while the Logging in message is displayed. \
![image](https://github.com/user-attachments/assets/b77b399f-639d-4397-b3f7-9ef8be7ab124)

Feel free to use it in our repository!