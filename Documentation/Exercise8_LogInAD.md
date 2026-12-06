# Exercise 8: Logging in with an Active Directory Domain Account

Scenario: Sarah has been given the company workstation, CLIENT01. As the IT Support technician, I need to verify that she can sign in using
her Active Directory account rather than the local account created during Windows installation.

In real companies, employees commonly use centrally managed domain accounts to sign in to their work computers. Helpdesk regularly troubleshoot login and account access problems. 

Logged in to Sarah Jones on the CLIENT01 machine, verifying domain login:

<img width="376" height="131" alt="image" src="https://github.com/user-attachments/assets/a8f44389-a10c-4735-8532-f20994b2ca87" />

Verifying Sarah's account on the domain controller, DC01:
1. Open Server Manager -> Tools -> Active Directory Users and Computers
2. Expand northstar.local
3. Open Northstar OU -> Employees
4. Find Sarah Jones
5. Check account is enabled

<img width="662" height="396" alt="image" src="https://github.com/user-attachments/assets/61fe3061-edf8-45ec-9679-3e016290c091" />
