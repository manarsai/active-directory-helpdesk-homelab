# Exercise 10 : Creating and Applying a Group Policy

In companies, IT administrators use GPOs to apply consistent security and desktop settings to employee computers. 

Creating a policy on DC01:

Procedure:
1. Sign in to DC01
2. Open Server Manager -> Tools -> Group Policy Management
3. Expand Forest: northstar.local -> Domains -> northstar.local
4. Right Click Northstar OU
5. Select Create a GPO in the domain, and Link it here.
6. I named the GPO "Northstar Employee Policy"

<img width="457" height="287" alt="image" src="https://github.com/user-attachments/assets/bb5bdead-602b-4488-95b8-224a619e7bf1" />
<img width="388" height="206" alt="image" src="https://github.com/user-attachments/assets/f116ad52-4dc6-4ce9-9f73-a94de934ef57" />


Configuring the policy:

1. Click Northstar Employee Policy
2. Select edit
3. User Configuration → Policies → Administrative Templates → Start Menu and Taskbar
4. Find Remove Run menu from Start Menu.
5. Double-click it, select Enabled, then click Apply → OK.

This policy removes the Run option from the Start menu for users in the Northstar OU. It's a simple example of centrally managing a user setting.

<img width="782" height="576" alt="image" src="https://github.com/user-attachments/assets/967e9a31-3dd1-452c-b998-cee377c54ac5" />
<br>
Test:<br><br>
<img width="476" height="133" alt="image" src="https://github.com/user-attachments/assets/5052842b-811c-468f-9e0d-7523525572d6" />
<img width="830" height="328" alt="image" src="https://github.com/user-attachments/assets/74c09a4b-ef3e-4d03-ba1b-50c79f347d1a" />
