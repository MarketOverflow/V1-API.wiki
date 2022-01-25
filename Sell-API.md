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