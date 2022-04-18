Welcome to the QbModels wiki!

The QbModels has the following paradigm. For the most part, there should be one Rq for each QBXML request defined in the SDK. The request names should match the requests defined in the SDK. At last count, I believe I have defined well over 100 query/add/mod requests. Once the request is sent to the Quickbooks RP, the QBXML response can then be passed into the appropriate {request type}Rs object.

If you hover the mouse over a property, you should now see intellisense on the property.
For example, if you hover over the property MatchCriterion, intellisense should show the following:

![image](https://user-images.githubusercontent.com/56395390/162215031-e6614010-6c58-487f-b6a4-02d9737a6509.png)

After creating a request, you can pass generate the QBXML by using ToString(). The RP will return a QBXML string that can then be passed into the appropriate {request type}Rs object. There should be a Qb__View object for each request defined by the SDK. One view can handle the Query/Add/Mod requests for the request type. Regardless if the request type is CustomerQueryRq or CustomerAddRq or CustomerModRq, the result of all three can be instantiated with the same view object.  In this case, CustomerRs (note that Customer is plural, most will be like that).

Each view should contain the following common properties: 
```
// QBXML response attributes 
* StatusCode 
* StatusSeverity 
* StatusMessage 
* RemainingCount 
* IteratorID

//QBXML error response 
* ParseError 
* ParseErrorXml
```

In the example of a Customer request, the view will also have the properties: 
```
Customers // List of customers in the QBXML response 
TotalCustomers // Count of customers in the QBXML response
```
![image](https://user-images.githubusercontent.com/56395390/162214061-2977ef8c-b1f5-4faf-918b-d43000dd58b1.png)
![image](https://user-images.githubusercontent.com/56395390/162214358-d5c573be-6e2c-4a3b-9cf0-769b9be30b76.png)

This is true for all the views.  For example; InvoiceRs will have Invoices and TotalInvoices properties and CheckRs will have Checks and TotalChecks properties.