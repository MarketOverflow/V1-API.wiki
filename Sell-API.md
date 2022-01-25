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

<table>
  <tr>
   <td>Parameter
   </td>
   <td>Data Type
   </td>
   <td>Required
   </td>
   <td>Description
   </td>
  </tr>
  <tr>
   <td colspan="4" >Lead
   </td>
  </tr>
  <tr>
   <td>LeadGenReferenceId
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>Affiliate Unique Lead Id
   </td>
  </tr>
  <tr>
   <td>LeadgenSite
   </td>
   <td>String
   </td>
   <td>Optional
   </td>
   <td>Affiliate Website

e.g.  www.affiliatesite.com.au
   </td>
  </tr>
  <tr>
   <td>LeadGenUsername
   </td>
   <td>String
   </td>
   <td>Required
   </td>
   <td>Affiliate User Name. Request from Overflow
   </td>
  </tr>
  <tr>
   <td>LeadGenPassword
   </td>
   <td>String
   </td>
   <td>Required
   </td>
   <td>Affiliate Password. Request from Overflow
   </td>
  </tr>
  <tr>
   <td>HasOpenLoan
   </td>
   <td>Bool
   </td>
   <td>Optional
   </td>
   <td>This field is used to determine if the customer has an open loan
   </td>
  </tr>
  <tr>
   <td>Title
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The title of customer. Valid values are:

    Mr
    Ms
    Mrs
    Miss
   </td>
  </tr>
  <tr>
   <td>FirstName
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The first name of the customer.
   </td>
  </tr>
  <tr>
   <td>LastName
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The last name of the customer.
   </td>
  </tr>
  <tr>
   <td>DateOfBirth
   </td>
   <td>datetime
   </td>
   <td>Required
   </td>
   <td>The date of birth of customer.

Format required YYYY-MM-DD

e.g. 1976-10-20
   </td>
  </tr>
  <tr>
   <td>DriversLicense
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The driver's license of the customer.
   </td>
  </tr>
  <tr>
   <td>MedicareNo
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The medicare number of the customer.
   </td>
  </tr>
  <tr>
   <td>ResidentialStatus
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The residential status of the customer. Valid values are:

        Rent
        Own
        Living with friends / family
   </td>
  </tr>
  <tr>
   <td>EmploymentStatus
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The employment status of the customer. Valid values are

        Full time
        Part time
        Self-employed
        Centrelink
        Unemployed
        Casual
   </td>
  </tr>
  <tr>
   <td>ReqLoanAmount
   </td>
   <td>double
   </td>
   <td>Required
   </td>
   <td>The requested loan amount of customer. No currency symbols or comma separations.  
Format: 1000.00
   </td>
  </tr>
  <tr>
   <td>LoanPurpose
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The purpose of the loan of the customer.  
Valid values are:

        Business expenses
        Car Maintenance / Rego
        Repaying Existing Debt
        Child / Dependent Related Expenses
        Education & Training
        Entertainment / Leisure / Gifts
        Everyday living
        Home Improvements/Goods /Furniture
        Luxury Purchase
        Medical / Dental
        Mortgage / Rent / Bond
        Personal Care
        Travel / Holiday
        Utilities
        Other
   </td>
  </tr>
  <tr>
   <td>IpAddress
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>The IP address of the customer.
   </td>
  </tr>
  <tr>
   <td>Product
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>This field is where the Product Description can be determined.  
Valid values are:
 
    SACC 
    MACC
    PL	
   </td>
  </tr>
  <tr>
   <td>IsSecured
   </td>
   <td>bool
   </td>
   <td>Optional
   </td>
   <td>This is a Boolean field to determine if the loan is secured.  true/false
   </td>
  </tr>
  <tr>
   <td>BankDetailsJsonData
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>Bank Statement JSON data in String format
   </td>
  </tr>
  <tr>
   <td>CustomValues
   </td>
   <td>string
   </td>
   <td>Optional
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>AcceptAntiHawking
   </td>
   <td>bool
   </td>
   <td>Required (if Immediate Response this must be True)
   </td>
   <td>This is a Boolean field to determine if the lead accepts the anti hawking conditions.  true/false
   </td>
  </tr>
  <tr>
   <td colspan="4" >Address
   </td>
  </tr>
  <tr>
   <td>StreetNumber
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' street number of the customer.
   </td>
  </tr>
  <tr>
   <td>Street
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' street name of the customer.
   </td>
  </tr>
  <tr>
   <td>City
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' city or suburb of the customer.
   </td>
  </tr>
  <tr>
   <td>PostCode
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' postcode of the customer.
   </td>
  </tr>
  <tr>
   <td>DateFrom
   </td>
   <td>datetime
   </td>
   <td>Required
   </td>
   <td>The date from which the customer has resided at the address.  
Format required  YYYY-MM-DD.

e.g. 1976-10-20
   </td>
  </tr>
  <tr>
   <td>AutoEmail
   </td>
   <td>Bool
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive email notification,  
true/false
   </td>
  </tr>
  <tr>
   <td>AutoSMS 
   </td>
   <td>Bool 
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive SMS notification,  
true/false
   </td>
  </tr>
  <tr>
   <td colspan="4" >State
   </td>
  </tr>
  <tr>
   <td>Code
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' state code of the customer.

        QLD
        NSW
        SA
        TAS
        VIC
        WA
        NT
        ACT
   </td>
  </tr>
  <tr>
   <td>Name
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td>The address' state name of the customer and it (should be the following below.)

  Queensland  
  New South Wales
  South Australia
  Tasmania
  Victoria
  Western Australia
  Northern Territory
  Australian Capital Territory

   </td>
  </tr>
  <tr>
   <td colspan="4" >Contact

   </td>
  </tr>
  <tr>
   <td>Email

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The primary email of the customer.

   </td>
  </tr>
  <tr>
   <td>Email2

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The secondary email of the customer.

   </td>
  </tr>
  <tr>
   <td>Landline

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The landline or home phone of the customer.

   </td>
  </tr>
  <tr>
   <td>Mobile

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The mobile of the customer.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Bank

   </td>
  </tr>
  <tr>
   <td>SortCode

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's sort code or BSB of the customer.

   </td>
  </tr>
  <tr>
   <td>AccountNumber

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's account number of the customer.

   </td>
  </tr>
  <tr>
   <td>AccountName

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The bank's account name of the customer.

   </td>
  </tr>
  <tr>
   <td>BankName

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The customer’s bank name.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Employer

   </td>
  </tr>
  <tr>
   <td>Address

   </td>
   <td>Address

   </td>
   <td>Optional

   </td>
   <td>The address of the customer’s employer.

   </td>
  </tr>
  <tr>
   <td>Contact

   </td>
   <td>Contact

   </td>
   <td>Optional

   </td>
   <td>The contact of the customer’s employer. E.g. Landline Number

   </td>
  </tr>
  <tr>
   <td>Name

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The name of customer’s employer.

   </td>
  </tr>
  <tr>
   <td>JobTitle

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The job title or position of the customer.

   </td>
  </tr>
  <tr>
   <td>TimeAtEmployer

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The employment tenure of the customer.

Valid values are

Less than 3 months
3 months to 1 year
More than 1 year
   </td>
  </tr>
  <tr>
   <td>Industry

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The industry of employer of the customer.

   </td>
  </tr>
  <tr>
   <td colspan="4" >Income

   </td>
  </tr>
  <tr>
   <td>NetPay

   </td>
   <td>double

   </td>
   <td>Required

   </td>
   <td>The net monthly pay of customer.  
No currency symbols or comma separations. Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>PayFrequency

   </td>
   <td>string

   </td>
   <td>Required

   </td>
   <td>The pay frequency of customer. Valid values are

    Weekly
    Fortnightly
    Monthly


   </td>
  </tr>
  <tr>
   <td>Other

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The other monthly income of the customer.  
No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>Benefits

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The monthly income from benefits of the customer. No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>NextPayDate

   </td>
   <td>datetime

   </td>
   <td>Required

   </td>
   <td>The next pay date of the customer. 
Format required YYYY-MM-DD.

e.g. 2018-06-05

   </td>
  </tr>
  <tr>
   <td>FollowingPayDate

   </td>
   <td>datetime

   </td>
   <td>Optional

   </td>
   <td>The following pay date of the customer. 
Format required YYYY-MM-DD.

e.g. 2018-06-20

   </td>
  </tr>
  <tr>
   <td>IsDirectDeposit

   </td>
   <td>bool

   </td>
   <td>Optional

   </td>
   <td>Field to use for checking If the customer doesn't get paid through direct deposit.  
true/false

   </td>
  </tr>
  <tr>
   <td colspan="4" >Expense

   </td>
  </tr>
  <tr>
   <td>Frequency

   </td>
   <td>string

   </td>
   <td>Optional

   </td>
   <td>The expense frequency of customer.

    Weekly
    Fortnightly
    Monthly
   </td>
  </tr>
  <tr>
   <td>Rent

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The rent/mortgage amount of customer.  
No currency symbols or comma separations. 
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>LoanCommitments

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The other loan commitments of the customer. No currency symbols or comma separations.  
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>Other

   </td>
   <td>other

   </td>
   <td>Optional

   </td>
   <td>The other expenses of the customer. No currency symbols or comma separations. 
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td colspan="4" >Bank Statement Processing

   </td>
  </tr>
  <tr>
   <td>TermsAgreed

   </td>
   <td>Bool

   </td>
   <td>Required (if NoBankStatement is True)

   </td>
   <td>Field to demonstrate the customer agreed to Overflow’s Terms and Conditions.

   </td>
  </tr>
  <tr>
   <td>NoBankStatement

   </td>
   <td>Bool

   </td>
   <td>Optional

   </td>
   <td>Field to use for checking If the customer will be processed without the bank statement. 

true/false

   </td>
  </tr>
</table>