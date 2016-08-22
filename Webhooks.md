## General description
Webhooks are pre-developed places in the WebVella ERP code execution where you can hook your own piece of code to be executed, thus implementing specific business logic of yours. These webhooks are available only for the ERP's web api implemented by the [Web Api Controller](/WebVella/WebVella-ERP/blob/master/WebVella.ERP.Web/Controllers/ApiController.cs)

There are two types of hooks - **filters** and **actions**. The main difference between them is that the filters are expected to return a predetermined object back, so the ERP code or another plugin hook can process it too. The webhook actions are not expected to return any result.

If you look inside the code you will find blocks starting with comment block like:
 
`//////////////////////////////////////////////////////////////////////////////////////
 //WEBHOOK FILTER << manage_relation_input_filter >>
 //////////////////////////////////////////////////////////////////////////////////////`

This is where your hook code will be executed. As you can see, we are inserting hooks in 4 places during the method execution cycle.

1. **Pre-validation webhook filter** -> here you can hook and alter the submitted object to the method, before it is validated by the system. This code will be executed outside a database transaction, so if any database changes are performed in this filter, they will be applied no matter the method's execution outcome.
2. **Post-validation webhook filter** -> here you can hook and alter the submitted object, after it is validated by the system. This code will be executed outside a database transaction, so if any database changes are performed in this filter, they will be applied no matter the method's execution outcome.
3. **Pre-save stage webhook filter** -> here you can hook and alter the submitted object or execute your own database changes, before the API performs the database save command. This code will be executed inside a database transaction, so if any database changes are performed in this filter, they will be applied rollbacked, if the database save is unsuccessful.
4. **Post-save webhook action** -> here you can hook and execute your own code after the methods database command is successfully executed. This code will be executed outside a database transaction, so if any database changes are performed in this action, they will be applied no matter the method's execution outcome.

## Webhook definition
To hook to a specific web api method execution stage, that supports webhooks, you will need the webhook name you want to use and the entity you want this hook to target. The targeted entity name is always needed for speed purposes and cannot be omitted at this stage.
To define a hook in your code, you need to put an attribute before a method of yours, in example:

`[WebHook("create_record_success_action", "wv_task")]`

This attribute will execute the method that follows, when a "task" record is successfully created by the [Web Api Controller](/WebVella/WebVella-ERP/blob/master/WebVella.ERP.Web/Controllers/ApiController.cs) -> CreateEntityRecord method

You can review plenty of examples in the [WebVella.Project plugin](/WebVella/WebVella-ERP/blob/master/WebVella.ERP.Project/WebHooks.cs)

## Webhook properties
### Webhook name
The name of the webhook is used as reference in your code, during the webhook registration. Each webhook - filter or action, has its own unique name (e.g. "manage_relation_input_filter")
### Targeted entity
### Passed object
### Expected result