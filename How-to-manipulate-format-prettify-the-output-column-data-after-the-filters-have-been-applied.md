"How can I manipulate the final page of output column data, after the filters have been applied?".

If so, you are in luck. DataTablesResult.Create takes a 3rd parameter, which allows you to transform the column values, and is only applied to the final page of results, after filtering/sorting has taken place.

The parameter is a Func, and you basically return an object with similarly named properties to the TDataRow, and those properties are used in place of the original column value. e.g.

`public class MessageRow`
`{`
    `public string CreatedDate{get;set;}`
    `public string User {get;set;} //want to search users by name`
    `public [DataTablesExclude] //don't want this as a column`
    `public string UserLink {get;set;}`
    `public string Text {get;set;}`
`}`
`...`
`IQueryable<MessageRow> messageRows = ...;`
`return DataTablesResult.Create(queryable, param, messageRow => new {`
     `CreatedDate = messageRow.CreatedDate.ToFriendlyTimeString(), `
     `User = "<a href='" + messageRow.UserLink + "'>" + messageRow.User + "</a>"`
`});`

The transform below would

* render a friendly formatted CreatedDate
* render a link for the User column
* leave the Text column unchanged ( but still as a visible column)