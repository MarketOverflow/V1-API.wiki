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


<table>
  <tr>
   <td><strong>Parameter</strong>
   </td>
   <td><strong>Data Type</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>Description</strong>
   </td>
  </tr>
  <tr>
   <td colspan="4" ><strong>Lead</strong>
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
<p>
e.g.  www.affiliatesite.com.au
   </td>
  </tr>
  <tr>
   <td><strong>LeadGenUsername</strong>
   </td>
   <td><strong>String</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>Affiliate User Name. Request from Overflow</strong>
   </td>
  </tr>
  <tr>
   <td><strong>LeadGenPassword</strong>
   </td>
   <td><strong>String</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>Affiliate Password. Request from Overflow</strong>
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
<p>
<strong><em>    Mr</em></strong>
<p>
<strong><em>    Ms</em></strong>
<p>
<strong><em>    Mrs</em></strong>
<p>
<strong><em>    Miss</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong>FirstName</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The first name of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>LastName</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The last name of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>DateOfBirth</strong>
   </td>
   <td><strong>datetime</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The date of birth of customer.</strong>
<p>
<strong>Format required YYYY-MM-DD</strong>
<p>
<strong>e.g. 1976-10-20</strong>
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
   <td><strong>ResidentialStatus</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The residential status of the customer. Valid values are:</strong>
<p>
<strong>        Rent</strong>
<p>
<strong>        Own</strong>
<p>
<strong>        Living with friends / family</strong>
   </td>
  </tr>
  <tr>
   <td><strong>EmploymentStatus</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The employment status of the customer. Valid values are</strong>
<p>
<strong>        Full time</strong>
<p>
<strong>        Part time</strong>
<p>
<strong>        Self-employed</strong>
<p>
<strong>        Centrelink</strong>
<p>
<strong>        Unemployed</strong>
<p>
<strong>        Casual</strong>
   </td>
  </tr>
  <tr>
   <td><strong>ReqLoanAmount</strong>
   </td>
   <td><strong>double</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The requested loan amount of customer. No currency symbols or comma separations.  \
Format: 1000.00</strong>
   </td>
  </tr>
  <tr>
   <td><strong>LoanPurpose</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The purpose of the loan of the customer.  \
Valid values are:</strong>
<p>
<strong><em>        Business expenses</em></strong>
<p>
<strong><em>        Car Maintenance / Rego</em></strong>
<p>
<strong><em>        Repaying Existing Debt</em></strong>
<p>
<strong><em>        Child / Dependent Related Expenses</em></strong>
<p>
<strong><em>        Education & Training</em></strong>
<p>
<strong><em>        Entertainment / Leisure / Gifts</em></strong>
<p>
<strong><em>        Everyday living</em></strong>
<p>
<strong><em>        Home Improvements/Goods /Furniture</em></strong>
<p>
<strong><em>        Luxury Purchase</em></strong>
<p>
<strong><em>        Medical / Dental</em></strong>
<p>
<strong><em>        Mortgage / Rent / Bond</em></strong>
<p>
<strong><em>        Personal Care</em></strong>
<p>
<strong><em>        Travel / Holiday</em></strong>
<p>
<strong><em>        Utilities</em></strong>
<p>
<strong><em>        Other</em></strong>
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
   <td>This field is where the Product Description can be determined.  \
Valid values are:
<p>

    SACC
<p>

    MACC
<p>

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
   <td>This is a Boolean field to determine if the loan is secured.  <strong>true/false</strong>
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
   <td>This is a Boolean field to determine if the lead accepts the anti hawking conditions.  <strong>true/false</strong>
   </td>
  </tr>
  <tr>
   <td colspan="4" ><strong>Address</strong>
   </td>
  </tr>
  <tr>
   <td><strong>StreetNumber</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The address' street number of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Street</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The address' street name of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>City</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The address' city or suburb of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>PostCode</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The address' postcode of the customer.</strong>
   </td>
  </tr>
  <tr>
   <td><strong>DateFrom</strong>
   </td>
   <td><strong>datetime</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The date from which the customer has resided at the address.  \
Format required  YYYY-MM-DD.</strong>
<p>
<strong>e.g. 1976-10-20</strong>
   </td>
  </tr>
  <tr>
   <td>AutoEmail
   </td>
   <td>Bool
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive email notification,  \
<strong>true/false</strong>
   </td>
  </tr>
  <tr>
   <td>AutoSMS 
   </td>
   <td>Bool 
   </td>
   <td>Optional
   </td>
   <td>Subscription to receive SMS notification,  \
<strong>true/false</strong>
   </td>
  </tr>
  <tr>
   <td colspan="4" ><strong>State</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Code</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong>The address' state code of the customer.</strong>
<p>
<strong><em>        E.G.</em></strong>
<p>
<strong><em>        QLD</em></strong>
<p>
<strong><em>        NSW</em></strong>
<p>
<strong><em>        SA</em></strong>
<p>
<strong><em>        TAS</em></strong>
<p>
<strong><em>        VIC</em></strong>
<p>
<strong><em>        WA</em></strong>
<p>
<strong><em>        NT</em></strong>
<p>
<strong><em>        ACT</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong>Name</strong>
   </td>
   <td><strong>string</strong>
   </td>
   <td><strong>Required</strong>
   </td>
   <td><strong><em>The address' state name of the customer and it (should be the following below.)</em></strong>

<table>
  <tr>
   <td><strong><em>        Queensland</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        New South Wales</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        South Australia</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        Tasmania</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        Victoria</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        Western Australia</em></strong>
   </td>
  </tr>
  <tr>
   <td><strong><em>        Northern Territory</em></strong>
<p>
<strong><em>        Australian Capital Territory</em></strong>
   </td>
  </tr>
  <tr>
   <td>
   </td>
  </tr>
</table>


   </td>
  </tr>
  <tr>
   <td colspan="4" >**Contact**

   </td>
  </tr>
  <tr>
   <td>**Email**

   </td>
   <td>**string**

   </td>
   <td>**Required**

   </td>
   <td>**The primary email of the customer.**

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
   <td>**Mobile**

   </td>
   <td>**string**

   </td>
   <td>**Required**

   </td>
   <td>**The mobile of the customer.**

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
   <td colspan="4" >**Employer**

   </td>
  </tr>
  <tr>
   <td>Address

   </td>
   <td>**Address**

   </td>
   <td>Optional

   </td>
   <td>The address of the customer’s employer.

   </td>
  </tr>
  <tr>
   <td>Contact

   </td>
   <td>**Contact**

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
   <td>**TimeAtEmployer**

   </td>
   <td>**string**

   </td>
   <td>**Required**

   </td>
   <td>**The employment tenure of the customer.**

**Valid values are**

**Less than 3 months**

**3 months to 1 year**

**More than 1 year**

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
   <td colspan="4" >**Income**

   </td>
  </tr>
  <tr>
   <td>**NetPay**

   </td>
   <td>**double**

   </td>
   <td>**Required**

   </td>
   <td>**The net monthly pay of customer.  \
No currency symbols or comma separations. Format: 1000.00**

   </td>
  </tr>
  <tr>
   <td>**PayFrequency**

   </td>
   <td>**string**

   </td>
   <td>**Required**

   </td>
   <td>**The pay frequency of customer. Valid values are**


    **Weekly**


    **Fortnightly**


    **Monthly**

   </td>
  </tr>
  <tr>
   <td>Other

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The other monthly income of the customer.  \
No currency symbols or comma separations.  \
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
   <td>The monthly income from benefits of the customer. No currency symbols or comma separations.  \
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td>**NextPayDate**

   </td>
   <td>**datetime**

   </td>
   <td>**Required**

   </td>
   <td>**The next pay date of the customer. \
Format required YYYY-MM-DD.**

**e.g. 2018-06-05**

   </td>
  </tr>
  <tr>
   <td>FollowingPayDate

   </td>
   <td>datetime

   </td>
   <td>Optional

   </td>
   <td>The following pay date of the customer. \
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
   <td>Field to use for checking If the customer doesn't get paid through direct deposit.  \
**true/false**

   </td>
  </tr>
  <tr>
   <td colspan="4" >**Expense**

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


<table>
  <tr>
   <td>        Weekly
   </td>
  </tr>
  <tr>
   <td>        Fortnightly
   </td>
  </tr>
  <tr>
   <td>        Monthly
   </td>
  </tr>
</table>


   </td>
  </tr>
  <tr>
   <td>Rent

   </td>
   <td>double

   </td>
   <td>Optional

   </td>
   <td>The rent/mortgage amount of customer.  \
No currency symbols or comma separations. \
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
   <td>The other loan commitments of the customer. No currency symbols or comma separations.  \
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
   <td>The other expenses of the customer. No currency symbols or comma separations. \
Format: 1000.00

   </td>
  </tr>
  <tr>
   <td colspan="4" >**Bank Statement Processing**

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

**true/false**

   </td>
  </tr>
</table>





