# Microsoft-Entra-ID-Security-Group-and-User-Provisioning

## Overview

Building out cloud identity administration skills in Microsoft Entra ID: creating a new user account, building a department security group, and assigning ownership and membership to mirror how a real organization provisions access for a new hire.

## Objectives


- Create a new internal user account in Entra ID with department and job title metadata
- Create a security group to represent a department's resource access
- Assign group owners for delegated administration
- Add the new user as a group member
- Verify group membership after creation


## Process

1. Creating the New User (Basics)

Opened the Microsoft Entra admin center, navigated to Users > New user > Create new user. On the Basics tab, set the user principal name to djames@[tenant].onmicrosoft.com, display name David James, and generated a password. Left "Account enabled" checked so the account would be active immediately.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112258.png?raw=true)

2. Setting Job and Contact Properties

On the Properties tab, filled in the identity and job information fields: first name David, last name James, user type Member, job title Sales, company name HouTech, and department Sales Department. Added contact information (street address, city, state) to match a real employee record and support future attribute-based access or reporting.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112409.png?raw=true)

3. Reviewing and Creating the User

Moved to Review + create to confirm all Basics and Properties fields before submission — user principal name, password, account status, and job/company details. Verified everything matched the intended Sales Department profile, then selected Create.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112758.png?raw=true)

4. Creating the Security Group

Navigated to Groups > New group. Set the group type to Security, named it "Sales Department," and gave it a description ("Security group for Sales department resource access"). Left membership type as Assigned, since group membership will be manually curated rather than dynamic.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112826.png?raw=true)

5. Adding Group Owners

Selected Owners > Add owners and assigned two owners to the group (the tenant Admin account and a department lead, Alex Johnson) so the group has delegated administrators who can manage membership going forward without needing full directory admin rights.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112548.png?raw=true)

6. Adding Group Members

Selected Members > Add members and searched the user list for the newly created account. Added David James as a member of the Sales Department group, representing the access a new Sales hire would need on day one.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112944.png?raw=true)

7. Confirming Group Configuration

Before finalizing, reviewed the New Group summary showing 2 owners selected and 1 member selected, confirming the group was configured correctly prior to clicking Create.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20112952.png?raw=true)

8. Verifying Membership

After creation, opened the Sales Department group's Members blade to confirm David James appears as a direct member, with the correct user type, email, and object ID. This step validates that the provisioning steps completed successfully end-to-end.

![image alt](https://github.com/Hamedadams01/Microsoft-Entra-ID-Security-Group-and-User-Provisioning/blob/main/Screenshot%202026-07-06%20113132.png?raw=true)
Outcome

Successfully provisioned a new Entra ID user and mapped them to a department security group with defined ownership — the same workflow an IT support or identity admin would follow when onboarding a new employee: create the account, populate job/department attributes, and grant group-based access rather than assigning permissions individually.
