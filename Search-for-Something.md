Χρησιμοποιουμε την μεθοδο  Index βαζοντας παραμετρους



`public ActionResult Index(string searchString, string bookGenre)`
        `{`
            `var GenreList = new List<string>();
            `var GenreQuery = from g in db.Books`
                             `orderby g.Genre`
                             `select g.Genre;`

            `GenreList = GenreQuery.Distinct().ToList();`

            `//GenreList.AddRange(GenreQuery.Distinct());`

            `ViewBag.BookGenre = new SelectList(GenreList);`

            `var books = from b in db.Books`
                        `select b;`

            `if (!String.IsNullOrWhiteSpace(searchString))`
            `{`
                `books = books.Where(b => b.Name.Contains(searchString));`
            `}`

            `if (!String.IsNullOrWhiteSpace(bookGenre))`
            `{`
                `books = books.Where(b => b.Genre == bookGenre);`
            `}`

            `return View(books);`
        `}`




VIEW Create a text box for the string
