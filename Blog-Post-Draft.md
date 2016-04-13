## Making the Stack Overflow Data Pipe Connector More Useful

In [this tutorial](https://github.com/ibm-cds-labs/simple-data-pipe-connector-oauth-template/wiki/How-to-Build-a-Simple-Data-Pipe-Connector) 
we showed you how to build a Simple Data Pipe Connector for Stack Overflow. The end result was a connector
that allowed users to select one of the top 30 most active tags on Stack Overflow and retrieve the 30 most
recent questions for that tag. While this served it's purpose as a gentle introduction to Data Pipe
Connector development we really didn't create a connector that was all that useful. 

In this post we are going to show you how to extend the Stack Overflow connector to provide real value and solve real problems.
The Simple Data Pipe SDK allows us to extend almost every part of the connector, including:
 
* Customizing the user interface for managing and running the connector.
* Adding custom properties to the connector configuration.
* Massaging or enhancing the data moved from the connector into Cloudant.

### Common Scenarios for Extending Simple Data Pipe Connectors

Before we tackle the Stack Overflow connector let's talk about some scenarios where you would want to extend a connector.

1. Connection Information.
  
    If your data source requires the user to provide more or different connection information you can
store custom properties in the Simple Data Pipe config document (stored in Cloudant) and customize
the _Connect_ page to allow users to enter those properties.  
    
2. Filtering, Paging, and Sorting.

    If you would like to provide custom filtering options to the user, such as a date range, or allow the user
to specify how many records to return and the order of those records, you can customize the _Filter Data_ page.

3. Data Smoothing and Aggregation.

	If you would like to massage, enhance, or aggregate your data with data from other data sets or
other data sources you can do that in your connector code. If you would like the user to be able to specify
how the data should be processed you can customize the _Activity_ page.

### The Data Pipe Config Document

When a user creates a new pipe a new document is stored in the `pipe_db` database in Cloudant.
Here is a document for a Stack Overflow pipe:

<pre>
{
  "_id": "fd1ffa968a467f73ce93d2a4720fdec4",
  "_rev": "28-666e0c198da190afafa275230e935a05",  
  "connectorId": "stackoverflow",
  "name": "stackoverflow-html-tag",
  "type": "pipe",
  "version": 1,
  <b>"clientId": "6812",</b>
  <b>"clientSecret": "ShxD2WxxxxxxSHxxJExX5x((",</b>
  "oAuth": {
    "accessToken": "(R38xxxxC8WxxxPMN*Sp8Q))"
  },
  "tables": [
    {
      "name": "javascript",
      "label": "javascript"
    },
    {
      "name": "java",
      "label": "java"
    },
    // ...
    {
      "name": "html",
      "label": "html"
    }
  ],
  "selectedTableName": "html",
  "selectedTableId": "html"
}
</pre>

In the example above I highlighted the `clientId` and `clientSecret` fields. These are fields required to authenticate
with Stack Overflow and are assigned by Stack Apps when you register a new application. These fields are 
entered by the user when they create a new Stack Overflow pipe.

The Simple Data Pipe SDK allows connector developers
to add any properties to this document. In the next section we will show you how to add another property required to authenticate with Stack Overflow.

### A Little Housekeeping on the Stack Overflow Connector

We are going to add some key features to the Stack Overflow Connector, but before we do so we need to "un-hardcode"
some things. When you register an application with [Stack Apps](https://stackaps.com) you are assigned a _Key_.
That key is required to connect to Stack Overflow. In the tutorial we hardcoded that key:
 
`var stackoverflowKey = 'VK4XJN3aq4fa3RXOGDJjPg((';`
 
We are going to change that by customizing the _Connect_ page. We start by copying the _pipeDetails.connection.html_ page
from the simple-data-pipe project into the simple-data-pipe-stackoverflow project (_simple-data-pipe/app.templates_ ->
_simple-data-pipe-connector-stackoverflow/lib/templates_).

We then add html for the user to enter the new field as show below:

```html
<div class="form_field" ng-class="{'has-error':!pipeConnectionForm.stackoverflowKey.$pristine && pipeConnectionForm.stackoverflowKey.$invalid}">
   <label for="stackoverflowKey" class="form_label">Key</label>
   <input type="text" class="input_text input_wide" name="stackoverflowKey" id="stackoverflowKey" required ng-model="selectedPipe.stackoverflowKey" placeholder="{{selectedConnector.label}} Key {{!pipeConnectionForm.stackoverflowKey.$pristine && pipeConnectionForm.stackoverflowKey.$invalid ? 'is required' : ''}}">
</div>
```

The user will now be required to enter the application _Key_ when they create a new pipe.

[SCREENSHOT]

This value will be stored in the config document for the pipe:

<pre>
{
  "_id": "fd1ffa968a467f73ce93d2a4720fdec4",
  ...
  "clientId": "6812",
  "clientSecret": "ShxD2WxxxxxxSHxxJExX5x((",
  <b>"stackoverflowKey": "VK4XJN3aq4fa3RXOGDJjPg((",</b>
  ...
}
</pre>

We can then access that variable in code as `pipe.stackoverflowKey`. To finish up we remove our hardcoded `stackoverflowKey` definition: 

~~`var stackoverflowKey = 'VK4XJN3aq4fa3RXOGDJjPg((';`~~
 
and replace `stackoverflowKey` with `pipe.stackoverflowKey`, for example:
 
<pre>
return new dataSourcePassportStrategy({
   clientID: pipe.clientId,
   clientSecret: pipe.clientSecret,
   callbackURL: global.getHostUrl() + '/authCallback',
   <b>key: pipe.stackoverflowKey</b>
},
</pre>


### Making the Stack Overflow Connector Useful

As developer advocates one of our jobs is to help developers who are experiencing issues with our products.
Most developers turn to Stack Overflow to ask questions when they run into trouble (over 11 million questions asked so far!).
We constantly monitor Stack Overflow for questions related to our products, or our personal expertise, to provide as much assistance to developers as possible.
We answer a lot of questions, and it would be nice to be able to track and analyze those questions.

When we took a look at the bare bones Stack Overflow connector it was easy to see where it was lacking:

* We need to be able to select less popular tags, such as `cloudant` or `apache-spark`.
* We need to be able to pull more than 30 questions! People ask a a lot of questions.
* We need to pull in the questions *and the answers* to those questions.

If we had all of this information it would enable us to:

* Find questions that we need to answer.
* Quickly lookup the answers to questions we have answered.
* Find out which of our products are most popular, or at least most difficult for developers.
* Run statistics to determine response time, acceptance rate, etc.

You get the picture, so let's make it happen!

## Add custom filters and paging

First, we are going to customize the _Filter_ page by adding a text field for users to enter a tag.
We are also going to add a list of paging options (30,100,500, etc).
We start by copying the _pipeDetails.connection.html_ page
 from the simple-data-pipe project into the simple-data-pipe-stackoverflow project (_simple-data-pipe/app.templates_ ->
 _simple-data-pipe-connector-stackoverflow/lib/templates_).



imagine if we had, in our dashboard, a way to query answers to questions

[11:55]
without leaving the dashboard

[11:55]
and before asking support for help

[11:55]
@markwats: @ptitzler ^

[11:57]
not suggesting we should undertake this project right now, but that’s a use case that’s been on my mind for a long time

[11:57]
“consolidating support"

