# Overview
The purpose of this document is to describe the technical interface of the API (Application Programming Interface) and its minimum data requirements. This document serves as the guide to integrate your site with Overflow.
Overflow offers two ways for you to integrate:
1. via SOAP
1. via REST

## SOAP
You can integrate using the SOAP (Simple Object Access Protocol) interface over HTTP. SOAP allows the API to make a strong definition of the required input and output for its different operations. This definition is described in a WSDL (Web Services Description Language) document.
For more information about SOAP and WSDL, please refer to W3C (World Wide Web Consortium) documentation, https://www.w3.org/TR/soap.

SOAP Endpoints:
* https://test.overflow.com.au/PingtreeService.svc
* https://www.overflow.com.au/PingtreeService.svc

WSDL:
* https://test.overflow.com.au/PingtreeService.svc?wsdl
* https://www.overflow.com.au/PingtreeService.svc?wsdl

The required elements, element order, and data fields as described in the WSDL are explained in the XSD.

XSD: https://www.overflow.com.au/PingtreeService.svc?xsd=xsd2

## REST
You can integrate using REST (REpresentational State Transfer) over HTTP. REST is a software architectural style that defines a set of constraints to be used for creating web services. Web services that conform to the REST architectural style, termed RESTful web services, provide interoperability between computer systems on the Internet. RESTful web services allow the requesting systems to access and manipulate textual representations of web resources by using a uniform and predefined set of stateless operations.

REST Endpoints:
* https://test.overflow.com.au/api/sell/lead
* https://www.overflow.com.au/api/sell/lead

# Process
## Affiliate Account
Before the affiliates can communicate to our API, they must secure the username 
and password, which will be required as part of the parameters when submitting a request.

```
<soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:tem="http://tempuri.org/" xmlns:lead="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract">
   <soapenv:Header/>
   <soapenv:Body>
      <tem:Sell>         
         <tem:lead>            
            <lead:LeadGenPassword>Password</lead:LeadGenPassword>            
            <lead:LeadGenUsername>Username</lead:LeadGenUsername>            
         </tem:lead>
      </tem:Sell>
   </soapenv:Body>
</soapenv:Envelope>
```
## Customer Loan data as Parameters
Collect the information needed for the loan application from your site, which will be filled as 
parameters to the SOAP message/envelope.  For information about SOAP envelope, please see 
https://www.w3.org/TR/2000/NOTE-SOAP-20000508/.

## Request Submission
Submit the request to the API with the required data/parameters. Please see section 

## Overflow Response
Overflow API returns a response message indicating if the application was accepted or denied.

If the application is accepted, the customer must complete the process with the lender that 
accepted the application. The **RedirectUrl** parameter in the response message provides the URL 
to complete the process.

```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0</a:Commission>
            <a:ErrorMessage/>
            <a:LeadGenName/>             
<a:RedirectUrl>https://www.overflow.com.au/v1/lead?lid=190EBFE37ED-69671EC272F-AB52256737-2EE416FDD6F-16-X03</a:RedirectUrl>
            <a:Sold>true</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>
```
If the application is denied, the Sold parameter will return a false response.
```
<s:Envelope xmlns:s="http://schemas.xmlsoap.org/soap/envelope/">
   <s:Body>
      <SellResponse xmlns="http://tempuri.org/">
         <SellResult xmlns:a="http://schemas.datacontract.org/2004/07/Leadmarketplace.Pingtree.Contract" xmlns:i="http://www.w3.org/2001/XMLSchema-instance">
            <a:Commission>0.0000</a:Commission>
            <a:ErrorMessage/>
            <a:LeadGenName/>
            <a:RedirectUrl/>
            <a:Sold>false</a:Sold>
         </SellResult>
      </SellResponse>
   </s:Body>
</s:Envelope>


```
# Request Parameter
The request takes the following parameters:

**Required fields are in bold.**