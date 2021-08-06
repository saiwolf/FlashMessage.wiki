# Getting Started

**Note:** Messages should be set in a **POST** method. TempData only exists for one page load. Setting it in a GET method would cause it show on every page load.

**Note:** Make sure you've added a `using SWMNU.Net.FlashMessage` to your code!

## Flash Messages
1. Reference the Flash Message partial somewhere in your app. A good location is in the `_Layout` partial.

    ```html
    <div class="container">
    <partial name="_FlashMessage" />
    <main role="main" class="pb-3">
        @RenderBody()
    </main>
    </div>
    ```

2. In your code, define a new instance of the `AlertMessage` class, then call `TempData.SetFlashMessage` when you're ready to set the Flash.

   ```c#
    var alertMessage = new AlertMessage()
    {
        Title = "Optional Title",
        Text = "Message Content.",
        Type = AlertType.Danger,
        Dismissible = true,
        UseBootstrap4 = false, // Set to `true` if you want to use Bootstrap 4.6.x
    };

    TempData.SetFlashMessage(alertMessage);

    return Page(); // or return View() for MVC.
   ```

## Form Messages

1. Reference the `_FormMessage` partial on the page/view you want the form alert to show.
   ```html
   <h2 class="text-center font-weight-bold">A Spiffy Title!</h2>
   <hr />
   <partial name="_FormMessage" />
   <!-- Form HTML -->
   ```
2. Gather the Model State errors using `ModelState.GetModelStateErrors()`
   ```c#
   var errorList = ModelState.GetModelStateErrors();
   ```
3. Convert the newly minted ```c#List<string>``` of ModelState errors from step 2 into a nice HTML unordered list string.
   ```c#
   var formErrors = MessageHelpers.BuildFormErrorString(errorsList);
   ```
4. Define a new instance of the `FormAlert` class:
   ```c#
   var formAlert = new FormAlert()
   {
       Title = "Uh oh...",
       Text = "Houston, we have a problem...",
       Type = AlertType.Danger,
       Dismissible = false,
       UseBootstrap4 = false, // Set to `true` if you want to use Bootstrap 4.6.x
       Errors = formErrors
   };
   ```
5. Call `TempData.SetFormMessage` to set the Form Alert to show on next page render.
   ```c#
   TempData.SetFormMessage(formAlert);
   ```
6. You can now return from the method using `Page()` or `View()`