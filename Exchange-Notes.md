### 3rd party tools for more advanced "disclaimers"

https://www.slipstick.com/addins/disclaimer-signature-tools-for-exchange-server/

Notable ones (i've email all of their support teams)
- exclaimer.com
- xlink.io
- codetwo.com

### Reading and modifying messages in the Exchange 2013 transport pipeline
https://msdn.microsoft.com/en-us/library/office/aa579261(v=exchg.150).aspx

### Managing Transport Agents
https://technet.microsoft.com/en-us/library/bb125175(v=exchg.150).aspx

### Mail Flow Rule Actions (Add BCC or Disclaimer to all emails)
https://technet.microsoft.com/en-us/library/aa998315(v=exchg.160).aspx

### Adding a "disclaimer" to all outgoing email in Exchange

https://technet.microsoft.com/en-us/library/dn600323(v=exchg.150).aspx
https://technet.microsoft.com/en-us/library/dn600437(v=exchg.150).aspx

### There is a way to register disclaimers from the command line

Can we generate a new footer say every 10 minutes and register that?
The script that generates the footer could be a shell script that fetches info from a database and formats a new footer. Or just fetches the fresh, fully-formatted html block from a remote server.

### See "Formatting your disclaimer" there is a place to add variables:

https://technet.microsoft.com/en-us/library/dn600437(v=exchg.150).aspx#Anchor_2

"Adding information for personalized signatures":
	
> If you want everyone to have signatures formatted the same way with the same information, you can add unique information for each employee, such as DisplayName, FirstName, LastName, PhoneNumber, Email, FaxNumber, and Department. This information must be enclosed in two percent signs (%%) on each side of the information. For example, to use DisplayName, you must use %%DisplayName%% in your disclaimer.

> When a disclaimer rule is triggered, the corresponding values for that user are inserted. The data comes from the sender's Active Directory user account (for on-premises Exchange Server), or from the sender’s Office 365 account for Exchange Online.

> For a complete list of attributes that can be used in disclaimers and personalized signatures, see the description for the ADAttribute property in Transport rule conditions (predicates) (Exchange Server), Mail flow rule conditions (predicates) (Exchange Online), or Transport rule conditions (predicates) (Exchange Online Protection).

*     DisplayName
*     FirstName
*     Initials
*     LastName
*     Office
*     PhoneNumber
*     OtherPhoneNumber
*     Email
*     Street
*     POBox
*     City
*     State
*     ZipCode
*     Country
*     UserLogonName
*     HomePhoneNumber
*     OtherHomePhoneNumber
*     PagerNumber
*     MobileNumber
*     FaxNumber
*     OtherFaxNumber
*     Notes
*     Title
*     Department
*     Company
*     Manager
*     CustomAttribute1 - CutomAttribute15

### Notes about using relays, mail transports (MTA), "send connectors"

- Use an intermediary MTA that allows for custom scripting
- exim is one example where someone used perl 

### Code examples for Exchange Server

https://code.msdn.microsoft.com/office/Exchange-2013-101-Code-3c38582c/view/SamplePack#content

### Analytics / Reporting for Exchange

https://www.manageengine.com/products/exchange-reports/index.html?ERPID=115&kw=%2Bexchange%20%2Bserver%20%2Btracking&adId=16567924229&gclid=Cj0KEQiA-_HDBRD2lomhoufc1JkBEiQA0TVMmoKUpmFf6t9vT1RofhM4exBQP94_ZNTunkhjwVItvBUaAoGN8P8HAQ

### 3rd party add-on for custom disclaimers in Exchange

https://www.codetwo.com/admins-blog/email-signatures-and-disclaimers-on-microsoft-exchange-servers-side/

### Charts of general email stats rather than about this specific email?