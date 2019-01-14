* Αλλαζουμε απο το WebConfig που εχουμε δημιουργησει στο WebForm

`<connectionStrings> <add name="SampleConnectionString" connectionString="Data Source=.\sqlexpress;Initial Catalog=Sample;Integrated Security=True"providerName="System.Data.SqlClient" /> /connectionStrings>`

και αλλαζουμε τα παρακατω

SampleConnectionString = BookStoreContext οπως το ονομα της βασης που δημιουργηθηκε στον φακελο Model

Sample = BookStoreDb

* Στο αρχειο Global.asax κανουμε using τα

using System.Data.Entity;//
using BookStore.Models;//

και προσθετουμε στην μεθοδο Application_Start() το

Database.SetInitializer(new BookDbInitializer());