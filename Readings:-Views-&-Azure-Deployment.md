**Layout in ASP.NET Core**


**What is a Layout**

- The layout typically includes common user interface elements such as the app header, navigation or menu elements, and footer.
- The layout defines a top level template for views in the app. Apps don't require a layout.
- Apps can define more than one layout, with different views specifying different layouts.

**Specifying a Layout**

- Razor views have a Layout property. Individual views specify a layout by setting this property
     - Layout = "_Layout";

- The layout specified can use a full path (for example, /Pages/Shared/_Layout.cshtml or /Views/Shared/_Layout.cshtml) or a partial name (example: _Layout).

- By default, every layout must call RenderBody. Wherever the call to RenderBody is placed, the contents of the view will be rendered.

**Sections**

- A layout can optionally reference one or more sections, by calling RenderSection
- Sections provide a way to organize where certain page elements should be placed
- If a required section isn't found, an exception is thrown
- To instruct the view engine to ignore the body or sections, call the IgnoreBody and IgnoreSection methods.


