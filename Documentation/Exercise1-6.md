## Contents of this documentation
Exercise 1: Creating a new employee account in Active Directory<br>
Exercise 2: Resetting an employee's password<br>
Exercise 3: Unlocking a locked employee account<br>
Exercise 4: Creating security groups<br>
Exercise 5: Creating Organisational Units (OU)<br>
Exercise 6: Disabling and Re-enabling an employee account<br>

Tools Used:
- Windows Server 2025
- Active Directory Users and Computers
- Active Directory Domain Services

## Exercise 1: Creating a new employee account in Active Directory
  
Procedure
1. Logged into Windows Server domain controller (DC01)
2. Opened Server Manager
3. Selected Tools and opened Active Directory Users and Computers
4. Expanded the northstar.local domain
5. Opened Users Container
6. Selected New -> User
7. Entered New User Sarah Jones and created user name sarah.jones
8. Set an initial password and option requiring user to change password at next logon

<img width="816" height="572" alt="image" src="https://github.com/user-attachments/assets/e55d437f-2ffc-4ac3-9b2e-b1b8c8cda646" />

<img width="435" height="377" alt="image" src="https://github.com/user-attachments/assets/27107f01-8226-42dc-a952-9d5fa3cc244a" />

<img width="441" height="377" alt="image" src="https://github.com/user-attachments/assets/188387c2-9f47-4866-9fdd-bba338665843" />

<img width="383" height="143" alt="image" src="https://github.com/user-attachments/assets/f1b30369-d526-4a7b-b41e-8f16da6f5447" />

## Exercise 2: Resetting an employee's password

Procedure
1. Opened Server Manager
2. Selected Tools and opened Active Directory Users and Computers
3. Expanded the northstar.local domain
4. Opened Users Container
5. Found Sarah Jones
6. Selected Reset Password

<img width="816" height="530" alt="image" src="https://github.com/user-attachments/assets/5571cfb7-856b-467a-a44b-b392fd1202a0" />

<img width="402" height="172" alt="image" src="https://github.com/user-attachments/assets/35023bc2-7725-43b8-81ce-cb5c7f33b536" />

## Exercise 3: Unlocking a locked employee account

Procedure:
1. Opened Server Manager
2. Selected Tools and opened Active Directory Users and Computers
3. Expanded nortstar.local
4. Found Sarah Jones
5. Selected Properties on Sarah Jones and opened the Account tab
6. Ticked "Unlock Account" Option and applied

<img width="557" height="281" alt="image" src="https://github.com/user-attachments/assets/9391ad04-43cb-458f-b4f7-0eb2e8ecb62c" />

## Exercise 4: Creating security groups

Procedure:
Creating the IT security group:
1. Open Server Manager
2. Select Tools and open Active Directory Users and Computers
3. Expand northstar.local
4. Select Users folder and New -> Group
5. Entered new group IT

Adding Sarah Jones to the group:
1. Find the IT group is Users folder and select it.
2. Select Properties
3. Open Members tab and click Add
4. Enter sarah.jones
5. Click check names and Apply

<img width="602" height="367" alt="image" src="https://github.com/user-attachments/assets/27065242-b568-46d1-bacc-302a9e30f36b" />

<img width="437" height="375" alt="image" src="https://github.com/user-attachments/assets/019c6ba3-a065-4494-8237-615b7bdc87f8" />

<img width="401" height="453" alt="image" src="https://github.com/user-attachments/assets/23e53996-aa5c-493e-840c-ed0d47609801" />

## Exercise 5: Creating Organisational Units (OUs) in Active Directory

An OU is like a folder insdie Active Directory. It helps an organisation organise its employees, computers and groups. 

Scenario: Northstar Solutions needs a more organised Active Directory structure to manage employee accounts, computers and security groups.

Procedure:
Creating the OU
1. Open Server Manager
2. Select Tools and open Active Directory Users and Computers
3. Expand northstar.local
4. Select New -> Organizational Unit
5. Create three more OUs inside this OU: Employees, Computers and Groups

Adding Sarah into Employees
1. Find Sarah Jones in the Users folder
2. Select Sarah Jones -> Move
3. Find the Northstar OU and select Employees OU

Adding IT security group (Exercise 4) into Groups
1. Find IT security Group in Users folder
2. Select IT Security group -> Move
3. Find the Northstar OU and select Groups OU


<img width="816" height="531" alt="image" src="https://github.com/user-attachments/assets/8dcd0715-e460-4e3b-93b4-e2bcc01abe81" />

<img width="440" height="230" alt="image" src="https://github.com/user-attachments/assets/7fd38e0a-250a-4e36-a9ac-efaba957ccb0" />

<img width="190" height="120" alt="image" src="https://github.com/user-attachments/assets/9d2ad047-66a5-4af3-a40d-b12be3975407" />

<img width="375" height="356" alt="image" src="https://github.com/user-attachments/assets/931066ff-3c6b-4b92-a1c7-7824cd1132d9" />

<img width="318" height="322" alt="image" src="https://github.com/user-attachments/assets/7786b8e4-538d-403e-b8ca-0eb4eb209df7" />


## Exercise 6: Disabling and Re-enabling an Employee Account

Scenario: Sarah Jones leaves Northstar. The Helpdesk temporarily disables her account without deleting it so she can no longer access the company systems. If Sarah comes back, her account can be re-enabled.

Procedure:
Disable Sarah's Account
1. Open Server Manager -> Tools -> Active Directory Users and Computers
2. Expand northstar.local
3. Open Northstar OU -> Employees
4. Find Sarah Jones
5. Right click -> Disable Account

Verify the account is disabled
1. Find Sarah's account
2. Look for a small downwards arrow on her user icon.

Re-enable the account
1.Find Sarah Jones
2. Right click -> Enable Account

<img width="597" height="266" alt="image" src="https://github.com/user-attachments/assets/e62ea39a-89e3-4b98-b89f-76f13d04ef02" />
<img width="327" height="192" alt="image" src="https://github.com/user-attachments/assets/e2df150c-0634-453f-a93f-8b40205d3595" />
<img width="98" height="52" alt="image" src="https://github.com/user-attachments/assets/91d30c47-8a77-4822-9e8f-37d9e6e1ff01" />
<img width="352" height="130" alt="image" src="https://github.com/user-attachments/assets/7a0994fd-47fc-4af5-b368-15932e3b77c0" />

## Exercise 7: Create a Windows 11 Pro Client VM (CLIENT01)

In an actual company, employees use their own computers to sign in to the company system. I'm going to simulate this by creating a separate virtual machine called CLIENT01. This will act as Sarah's work computer. 




