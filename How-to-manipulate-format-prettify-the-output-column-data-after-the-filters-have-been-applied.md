
The IQueryable that is passed as the first parameter should be IQuerable<TViewModel> where the properties correspond to the columns you want in the table, and the properties are of the rich Types (e.g. DateTime etc.) so that filters/sorts can be issued correctly.

The filters/sort/skip/take are applied to the IQueryable, and a page of results is generated. This is when we do a final transform to prettify any columns which need it.

The 3rd parameter, `Func<TViewModel, object> transform` is then run against each TViewModel in the page of results, and the properties from the transform result are merged over the properties from the TViewModel. This allows you to replace the column values with html or other values.


```

public class MessageRow
{
    public string CreatedDate{get;set;}
    public string User {get;set;} //want to search users by name
    public [DataTablesExclude] //don't want this as a column
    public string UserLink {get;set;}
    public string Text {get;set;}
}


// in your controller
public ActionResult GetData(DataTablesParam param)
return DataTablesResult.Create(queryable, param, messageRow => new {
     IQueryable<MessageRow> messageRows = someDataSource.Select(dataEntity => new MessageRow(dataEntity));

     CreatedDate = messageRow.CreatedDate.ToFriendlyTimeString(), 
     User = "<a href='" + messageRow.UserLink + "'>" + messageRow.User + "</a>"
});

```

The transform would

* render a friendly formatted CreatedDate
* render a link for the User column
* leave the Text column unchanged ( but still as a visible column)