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

<em>    Mr</em>

<em>    Ms</em>

<em>    Mrs</em>

<em>    Miss</em>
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

<em>        Business expenses</em>

<em>        Car Maintenance / Rego</em>

<em>        Repaying Existing Debt</em>

<em>        Child / Dependent Related Expenses</em>

<em>        Education & Training</em>

<em>        Entertainment / Leisure / Gifts</em>

<em>        Everyday living</em>

<em>        Home Improvements/Goods /Furniture</em>

<em>        Luxury Purchase</em>

<em>        Medical / Dental</em>

<em>        Mortgage / Rent / Bond</em>

<em>        Personal Care</em>

<em>        Travel / Holiday</em>

<em>        Utilities</em>

<em>        Other</em>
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

<em> 
    SACC
	</em>

<em> 
    MACC
	</em>

<em>
    PL
	</em>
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

<em>        E.G.</em>

<em>        QLD</em>

<em>        NSW</em>

<em>        SA</em>

<em>        TAS</em>

<em>        VIC</em>

<em>        WA</em>

<em>        NT</em>

<em>        ACT</em>
   </td>
  </tr>
  <tr>
   <td>Name
   </td>
   <td>string
   </td>
   <td>Required
   </td>
   <td><em>The address' state name of the customer and it (should be the following below.)</em>

<table>
  <tr>
   <td><em>        Queensland</em>
   </td>
  </tr>
  <tr>
   <td><em>        New South Wales</em>
   </td>
  </tr>
  <tr>
   <td><em>        South Australia</em>
   </td>
  </tr>
  <tr>
   <td><em>        Tasmania</em>
   </td>
  </tr>
  <tr>
   <td><em>        Victoria</em>
   </td>
  </tr>
  <tr>
   <td><em>        Western Australia</em>
   </td>
  </tr>
  <tr>
   <td><em>        Northern Territory</em>

<em>        Australian Capital Territory</em>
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





