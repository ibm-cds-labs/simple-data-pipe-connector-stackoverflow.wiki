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

	If you would like to massage, enhance, or aggregate your data with data from other data sets or other data sources you can do that in your connector code.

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

[[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-stackoverflow/img/ss_connect.png]]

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
Most developers turn to Stack Overflow to ask questions when they run into trouble (over 11 million questions asked to date!).
We constantly monitor Stack Overflow for questions related to our products, or our personal expertise, to provide as much assistance to developers as possible.
We answer a lot of questions, and it would be nice to be able to track and analyze those questions.

When we took a look at the bare bones Stack Overflow connector it was easy to see where it was lacking:

* We need to be able to select less popular tags, such as `cloudant` or `apache-spark`.
* We need to be able to pull more than 30 questions! People ask a a lot of questions.
* We need to pull in the questions *and the answers* to those questions.

If we had all of this information it would enable us to:

* Find questions that we need to answer.
* Quickly lookup the answers to questions we have already answered.
* Find out which of our products are most popular, or at least most difficult for developers.
* Run statistics to determine response time, acceptance rate, etc.

You get the picture, so let's make it happen!

## Adding Custom Filters and Paging

First, we are going to customize the _Filter_ page by adding a text field for users to enter a tag. We are also going to add a list of paging options.
Finally, we will add a checkbox that will allow a user to specify whether or not  to retrieve the answers.

We start by copying the _pipeDetails.connection.html_ page
 from the simple-data-pipe project into the simple-data-pipe-stackoverflow project (_simple-data-pipe/app.templates_ -> simple-data-pipe-connector-stackoverflow/lib/templates_). We then add the following HTML:
 
```html
<div class="form_field" ng-if="selectedPipe.selectedTableId == 'custom'">
    <label for="custom_tags" class="form_label">Custom Tags (comma separated)</label>
    <input type="text" class="input_text" name="customTags" id="custom_tags" required ng-model="selectedPipe.customTags" placeholder="cloudant,apache-spark">
</div>
<div class="form_field">
    <label for="custom_tags" class="form_label">Number of Questions per Tag</label>
    <select class="input_select" id="questions_count" name="questionCount" ng-model="selectedPipe.questionCount">
        <option value="100">100</option>
        <option value="200">200</option>
        <option value="500">500</option>
        <option value="1000">1000</option>
    </select>
</div>
<div class="form_field">
    <input type="checkbox" name="downloadAnswers" id="download_answers" required ng-model="selectedPipe.downloadAnswers"> Download Answers
</div>
<div class="form_field">
    <input type="checkbox" name="downloadAnswers" id="download_answers" required ng-model="selectedPipe.downloadAnswers"> Download Answers
</div>
```

[[https://raw.githubusercontent.com/wiki/ibm-cds-labs/simple-data-pipe-connector-stackoverflow/img/ss_filter.png]]

We are now storing three new properties in the pipe:

<pre>
{
  "_id": "8237fa1bd2ea945cee7f89f71c1fa112",
  "_rev": "98-694fb538c0a10d2245658cb90c5e6c1c",
  "connectorId": "stackoverflow",
  ...
  <b>"customTags": "apache-spark,cloudant,dashdb",
  "questionCount": "500",
  "downloadAnswers": true</b>
}
</pre>

After we update our code to use these properties and run our pipe we can see the results in Cloudant:

<pre>
{
  "_id": "0506c2a366b431fbbdf939f4aae574a3",
  "_rev": "1-27c2ab3a997fa0cd73fd5f3cfe0168f4",
  <b>"tags": [
    "java",
    "nosql",
    "cloudant"
  ],</b>
  "owner": {
    "user_id": 3052176,
    ...
  },
  <b>"is_answered": false,</b>
  <b>"answer_count": 1,</b>
  ...
  "question_id": 29216049,
  "title": "Updating Cloudant database using Java",
  "body": "Was wondering if it possible to write code in Java that will update the entries in my Cloudant database?",
  <b>"answers": [</b>
    {
      "owner": {
        "user_id": 4284412,
        ...
      },
      "is_accepted": false,
      "question_id": 29216049,
      "body": "Yes,  Its possible to write JAVA code to update entries / documents in Cloudant database.  You need to use the java-cloudant driver.  Please have a look at the following project on github."
      ...
    }
  ],
  ...
}
</pre>

As you can see we are now retrieving and associating answers with questions. In the next section we will show you how you can create custom queries to find data that matters.

### Querying the Stack Overflow Data

We are going to start by creating a new design document that will allow us to aggregate and search our Stack Overflow data. Specifically, we will create views and search indexes to: 

* Get the number of questions for a tag that have or have not been answered.
* Get the number of questions for a tag that have or have not been accepted (by the owner of the question).
* Get a list of questions for a tag that have no answers.

This will allow us to:

* Determine which products are the most popular.
* Determine which products are being best supported by looking at the % of questions answered.
* Find a list of questions that do not have answers, so we can provide better support to those developers.  

Here is the design document:

```json
{
  "_id": "_design/questions",
  "views": {
    "by_tag": {
      "reduce": "_sum",
      "map": "function (doc) {\n  if (doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      emit(doc.tags[i], 1);\n    }\n  }\n}"
    },
    "by_tag_accepted": {
      "reduce": "_sum",
      "map": "function (doc) {\n  if (doc.is_answered && doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      emit(doc.tags[i], 1);\n    }\n  }\n}"
    },
    "by_tag_not_accepted": {
      "reduce": "_sum",
      "map": "function (doc) {\n  if (! doc.is_answered && doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      emit(doc.tags[i], 1);\n    }\n  }\n}"
    },
    "by_tag_answered": {
      "reduce": "_sum",
      "map": "function (doc) {\n  if (doc.answer_count && doc.answer_count > 0 && doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      emit(doc.tags[i], 1);\n    }\n  }\n}"
    },
    "by_tag_not_answered": {
      "reduce": "_sum",
      "map": "function (doc) {\n  if (! doc.is_answered && doc.answer_count == 0 && doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      emit(doc.tags[i], 1);\n    }\n  }\n}"
    }
  },
  "language": "javascript",
  "indexes": {
    "by_tag": {
      "analyzer": "standard",
      "index": "function (doc) {\n  if (doc.tags && doc.tags.length > 0) {\n    for (var i=0; i<doc.tags.length; i++) {\n      index(\"tag\", doc.tags[i]);\n    }\n  }\n}"
    },
    "by_tag_answer_status": {
      "analyzer": "standard",
      "index": "function (doc) {\n  index(\"accepted\", doc.is_answered);\n  index(\"answered\", doc.answer_count > 0);\n  if (doc.tags) {\n    for (var i=0; i<doc.tags.length; i++) {\n      index(\"tag\",doc.tags[i]);\n    }\n}\n}"
    }
  }
}
```

Here are the views that we created and can query:

* `questions/by_tag`: will return the total number of questions for a tag.
* `questions/by_tag_accepted`: will return the total number accepted questions for a tag.
* `questions/by_tag_not_accepted`: will return the total number of questions that have not been accepted for a tag.
* `questions/by_tag_answered`: will return the total number accepted questions for a tag.
* `questions/by_tag_not_answered`: will return the total number of questions that have not been accepted for a tag.

Previously we created a data pipe with 3 custom tags (`apache-spark`,`cloudant`, and `dashdb`).

The first thing we are going to do is look at total questions for each tag. We'll do this by querying the `questions/by_tag` view. For the `cloudant` tag this query would look something like this:

`https://account.cloudant.com/stackoverflow_custom/_design/questions/_view/by_tag?group=true&key=%22cloudant%22`

Here are the results:

```json
{"rows":[
    {"key":"cloudant","value":476}
]}
```

So, there have been 476 questions labeled with the tag `cloudant`. If we run the same query for `apache-spark` and `dashdb` we can see which product is the most popular on Stack Overflow:

| Tag          | # Questions |
|:-------------|:------------|
| apache-spark | 502         |
| cloudant     | 476         |
| dashdb       | 58          |


Let's see how well these products are being supported by querying the `questions/by_tag_not_answered_` view.

`https://account.cloudant.com/stackoverflow_custom/_design/questions/_view/by_tag_not_answered_?group=true&key=%22cloudant%22`

```json
{"rows":[
    {"key":"cloudant","value":476}
]}
```

The results are:

| Tag          | # Questions | # Unanswered | % Unanswered |
|:-------------|:------------|:-------------|:-------------|
| apache-spark | 502         | 185          | 36.9         |
| cloudant     | 476         | 49           | 10.3         |
| dashdb       | 58          | 5            | 8.6          |


The `apache-spark` tag has, by far, the most open questions of the three tags. We created a search index that allow us to find questions without answers. We can query the `questions/by_tag_answer_status` index as follows:
 
```json
{
   "total_rows":185,
   "bookmark":"g1AAAACeeJzLYWBgYMpgTmHQSElKzi9KdUhJMtZLytVNSczRLS5JzEtJLEox1EvOyS9NScwr0ctLLckB6UhyAJJJ8f___8_KYHJz4Hz7AchnSJRCNcmICJPyWEA6DwApoGH3waZxS58Bm8aWBQBIRjFO",
   "rows":[
      {
         "id":"f74f323a1c531ef4c5ef6faf3fe2e074",
         "order":[
            3.3885726928710938,
            6
         ],
         "fields":{

         },
         "doc":{
            "_id":"f74f323a1c531ef4c5ef6faf3fe2e074",
            "_rev":"1-5c6a960c4457a7382cbb0729c0844137",
            "tags":[
               "apache-spark"
            ],
            "owner":{
               "reputation":24,
               "user_id":1935652,
               "user_type":"registered",
               "profile_image":"https://www.gravatar.com/avatar/08f8b49c4d6d3f06b863b932a8aa507c?s=128&d=identicon&r=PG",
               "display_name":"loba76",
               "link":"http://stackoverflow.com/users/1935652/loba76"
            },
            "is_answered":false,
            "view_count":3,
            "answer_count":0,
            "score":1,
            "last_activity_date":1460620372,
            "creation_date":1460620372,
            "question_id":36616897,
            "link":"http://stackoverflow.com/questions/36616897/task-data-locality-no-pref-when-is-it-used",
            "title":"Task data locality NO_PREF. When is it used?",
            "body":"According to Spark doc, there are 5 levels of data locality...",
            "pt_type":"custom"
         }
      },
      {
         "id":"d173ca7647eac111020df96c264137bc",
         "order":[
            3.241180419921875,
            26
         ],
         "fields":{

         },
         "doc":{
            "_id":"d173ca7647eac111020df96c264137bc",
            "_rev":"1-da417d2f33a20d20a387ecc85bdb5633",
            "tags":[
               "apache-spark"
            ],
            "owner":{
               "reputation":143,
               "user_id":5245972,
               "user_type":"registered",
               "accept_rate":60,
               "profile_image":"https://www.gravatar.com/avatar/f6b46c1326c67bb81409355824908f90?s=128&d=identicon&r=PG&f=1",
               "display_name":"Kramer Li",
               "link":"http://stackoverflow.com/users/5245972/kramer-li"
            },
            "is_answered":false,
            "view_count":12,
            "answer_count":0,
            "score":0,
            "last_activity_date":1460378894,
            "creation_date":1460378894,
            "question_id":36549142,
            "link":"http://stackoverflow.com/questions/36549142/can-i-use-checkpoint-for-spark-in-this-way",
            "title":"Can I use checkpoint for Spark in this way?",
            "body":"The spark doc said about checkpoint...",
            "pt_type":"custom"
         }
      }
   ]
}
```