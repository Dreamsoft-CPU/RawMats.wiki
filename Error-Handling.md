# Error Handling 101
This wiki page details how we should handle errors, either on-screen or the error page redirect!

## Materials
[Supabase Auth Error Codes](https://supabase.com/docs/guides/auth/debugging/error-codes)

## On-screen errors
For on-screen errors, such as invalid credentials when logging in, the server-side will first detect this.

In this example, we have logging in with invalid credentials.
```ts
const { error } = await supabase.auth.signInWithPassword({
      email,
      password,
    });

    if (error) {
      if (error.code === "invalid_credentials") {
        return { error: "Invalid email or password" };
      }
      return { error: error.message };
    }

    revalidatePath("/", "layout");
    redirect("/");
```
The Supabase Client will detect the code which is invalid credentials, it will return an error object to the frontend.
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
The frontend also takes this specific error and parses the messages and displays it on the frontend
![image](https://github.com/user-attachments/assets/4e2c7ebc-7492-4469-815a-a5da90b2770a)

If the specific error is not expected, it will redirect to the error page, stating that it is an unexpected error.

## Other errors
For other errors, if it cannot be displayed on screen, they must be redirected to the error page.
The error page parses two search parameters **code** and **message**, which displays them on screen
If there are no parameters, it will simply display the unexpected error.

## Things to note
Please try to think of the possible errors that at the very least we are able to cover, it doesn't have to be every error though! <3