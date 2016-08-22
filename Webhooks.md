Webhooks are pre-developed places in the WebVella ERP code execution where you can hook your own piece of code to be executed, thus implementing specific business logic of yours. These webhooks are available only for the ERP's web api implemented by the [Web Api Controller](/WebVella/WebVella-ERP/blob/master/WebVella.ERP.Web/Controllers/ApiController.cs)
If you look inside the code you will find blocks starting with comment block like 
`//////////////////////////////////////////////////////////////////////////////////////
 //WEBHOOK FILTER << manage_relation_input_filter >>
 //////////////////////////////////////////////////////////////////////////////////////`