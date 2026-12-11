# Create and Link a Group Policy Object

**Purpose:** Block Control Panel and Settings for users in a specific OU by creating a Group Policy Object (GPO) and linking it to that OU.

**Environment:** DC01 (Windows Server 2022), CLIENT01 (Windows 11 Enterprise), domain lab.local

## Prerequisites

- Signed in to DC01 as a Domain Admin.
- The target OU exists (here: Departments > Sales).
- The test user (testuser) is inside that OU. This is a User Configuration policy, so it only applies to users in the OU it's linked to.
- CLIENT01 is joined to the domain.

## Procedure

1. On DC01, open **Server Manager > Tools > Group Policy Management.**
2. Expand **Forest: lab.local > Domains > lab.local > Departments.**
3. Right-click Sales and choose **Create a GPO in this domain,** and **Link it here.**
4. Name the GPO User - Block Control Panel and click OK.

    ![GPO linked to the Sales OU](../images/gpo-01-linked-to-sales.png)

5. Under Sales, right-click the new GPO and choose Edit.
6. Go to **User Configuration > Policies > Administrative Templates > Control Panel.**
7. Double-click Prohibit access to Control Panel and PC settings, select Enabled, and click OK.

    ![Prohibit access to Control Panel policy set to Enabled](../images/gpo-02-setting-enabled.png)

8. Close the editor.

## Verification

1. On CLIENT01, sign in as LAB\testuser.
2. Open PowerShell and run: 
`gpupdate /force`
3. Sign out and back in. User policies apply at logon.
4. Try to open Settings or Control Panel. Access should be blocked with a message about restrictions on the computer.

    ![Settings blocked by Group Policy on CLIENT01](../images/gpo-03-settings-blocked.png)

5. Run:
`gpresult /r /scope user`
Confirm User - Block Control Panel appears under Applied Group Policy Objects.

    ![gpresult output listing the applied GPO](../images/gpo-04-gpresult.png)