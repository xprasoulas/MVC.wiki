Στον Controller έχουμε ένα action με 2 παραμέτρους

`public ActionResult HelloName(string name, int numHellos = 20)`

        `{`
            `ViewBag.Message = "Hello " + name;`
            `ViewBag.NumHellos = numHellos;`
            `return View();`
        `}`
στα View στον HelloName.cshtml έχουμε μια unordered list με μια επανάληψη

`<ul>`
    `@for (int i = 1; i < numHellos; i++)`
    `{`
        `<li>Message</li>`
    `}`
`</ul>`
ViewBag only transfers data from controller to view, not visa-versa. ViewBag values will be null if redirection occurs.

You can use ViewBag objects for small amounts of data, transferring it from the controller to the view. It will work well for such cases as:

Shopping carts
Dropdown lists options
Widgets
Aggregated data
In the case of ASP.NET  MVC, you have three ways to pass data from the controller to the view. These are

ViewBag,
ViewData and
TempData.



Filter pages by title
Pages

