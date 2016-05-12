The following module is used to define responses for the input values. Currently, version 1.0 supports radio inputs and database identifiers.
    ``` php
    $leaveResponse = new WFA\DefineResponses\DefineResponses("undergrad",0,"generation");  
    $leaveResponse->DefineParameters(['acadpurpose_undergrad','otherpurpose_undergrad']);
    $leaveResponse->addResponses(['TRUE', 'FALSE'], "0");
    $leaveResponse->addResponses(['FALSE', 'TRUE'], "0");
    ```

First define the parameters using the names defined for entries in the form builder module. The function DefineParameters takes the form entries name in a dictionary. The function addResponse expects the values of the parameters again in a dictionary with the corresponding response.