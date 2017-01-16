### Adding a "disclaimer" to all outgoing email in Exchange

https://technet.microsoft.com/en-us/library/dn600323(v=exchg.150).aspx
https://technet.microsoft.com/en-us/library/dn600437(v=exchg.150).aspx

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


`<div style="font-size:9pt;  font-family: 'Calibri',sans-serif;">`
`%%displayname%%</br>`
`%%title%%</br>`
`%%company%%</br>`
`%%street%%</br>`
`%%city%%, %%state%% %%zipcode%%</div>`
`&nbsp;</br>`
`<div style="background-color:#D5EAFF; border:1px dotted #003333; padding:.8em; ">`
`<div><img alt="Fabrikam"  src="http://fabrikam.com/images/fabrikamlogo.png"></div>`
`<span style="font-size:12pt;  font-family: 'Cambria','times new roman','garamond',serif; color:#ff0000;">HTML Disclaimer Title</span></br>`
`<p style="font-size:8pt; line-height:10pt; font-family: 'Cambria','times roman',serif;">This message contains confidential information and is intended only for the individual(s) addressed in the message. If you are not the named addressee, you should not disseminate, distribute, or copy this e-mail. If you are not the intended recipient, you are notified that disclosing, distributing, or copying this e-mail is strictly prohibited.  </p>`
`<span style="padding-top:10px; font-weight:bold; color:#CC0000; font-size:10pt; font-family: 'Calibri',Arial,sans-serif; "><a href="http://www.fabrikam.com">Fabrikam, Inc. </a></span></br></br>`
`</div>`