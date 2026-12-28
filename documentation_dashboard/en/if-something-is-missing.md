# 5. If something is missing

What each person sees in the dashboard depends on their permissions. If a user is missing a section or a button, check the permissions of the groups they belong to.

| What happens | What to check |
|---|---|
| A user stopped seeing **Validations** or **Revalidations** after joining a group | The group replaces their initial permissions. Add to the group the validations and revalidations permissions they should keep. |
| A user does not see a permission change yet | Changes can take up to 5 minutes to appear. The user can sign out and sign in again to see them sooner. |
| A user does not appear in a group's user list | Only the company's active regular users with dashboard access appear. Your own account does not appear. |
| A group cannot be created with a given name | Another group in the company already uses that name, or a deleted group used it. Choose a different name. The name allows up to 80 characters. |
| Saving shows that a permission needs another one | A permission that the selected permission depends on is missing. Select the main permission and save again. |
| Removing a permission clears others | Those permissions depended on the one you removed. If you need them, select them again together with the permission they depend on. |
| **New group** does not appear, or a group's permissions cannot be changed | `client_admin.manage_groups` is required. |
| A group's users cannot be changed | `client_admin.assign_group_members` is required. |
| **Delete** does not appear | `client_admin.delete_group` is required. |
| A **Company administration** tab does not appear | The permission to view that tab is required: `client_admin.security`, `client_admin.permissions`, `client_admin.notifications` or `client_admin.security_alert_emails`. |
| A tab is visible, but its changes cannot be saved | The permission to edit it is required: `client_admin.require_mfa`, `client_admin.edit_notifications` or `client_admin.edit_security_alert_emails`. |
| **Customization** is missing tabs or the **Save** button | Each section's permission is required, and `customization.save` is required to save. |
| The **Download** button in a validation's detail is disabled | The validation has no files available to download. |
| The reasons related to the document do not appear | That information is shown when it is available for the company and the user has `verifications.view_document_reasons`. |
| The GPS location, IP location, OCR validation, sociodemographic information, watch list or revalidations do not appear | That information depends on the contract with Become. If the contract does not include it, it does not appear even if the user has the corresponding permission. |
