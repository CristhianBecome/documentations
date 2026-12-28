# 4. Permissions you can assign from a group

A group can include the permissions you have as a client administrator. If the group includes administration permissions, the regular users in the group will be able to use those features within their company.

The **Requires** column shows the permission each one depends on. When you select a permission, its requirements are selected automatically.

## Validations

![Validations list with the icon that opens the detail](./assets/verifications.png)

| Permission | What it allows | Requires |
|---|---|---|
| `verifications.view` | Open **Validations**. | — |
| `verifications.list` | View the company's list of validations. | `verifications.view` |
| `verifications.detail` | Open the detail of a validation with the eye icon. | `verifications.list` |
| `verifications.download_pdf` | Download a validation as PDF from the **Download** button in its detail. | `verifications.detail` |
| `verifications.export_pdf` | Export a validation as PDF. | `verifications.detail` |
| `verifications.view_media` | View the validation's images. | `verifications.detail` |
| `verifications.view_document_reasons` | View the reasons related to the document, when that information is available for the company. | `verifications.detail` |
| `verifications.view_gps` | View the validation's GPS location. | `verifications.detail` |
| `verifications.view_ip` | View the IP address validation. | `verifications.detail` |
| `verifications.view_user_agent` | View the device and browser information. | `verifications.detail` |
| `verifications.view_ocr` | View the document reading validation. | `verifications.detail` |
| `verifications.view_ubica` | View the person's sociodemographic information. | `verifications.detail` |
| `verifications.view_watchlist` | View the summary and matches on restricted lists. | `verifications.detail` |
| `verifications.view_timeline` | View the verification process timeline. | `verifications.detail` |

### Information that depends on the contract with Become

Some permissions you can assign from a group show information that depends on the contract with Become. Even if the group includes the permission, that information does not appear if the contract does not include it.

In the image, each permission name is placed in the area of the screen where its information would appear.

![Validation detail with each permission name in the area where its information would appear](./assets/verification-detail-permissions.png)

| Permission | Information that depends on the contract with Become |
|---|---|
| `verifications.view_document_reasons` | Reasons related to the document, in **Verification Flags**. |
| `verifications.view_gps` | **GPS Location**. |
| `verifications.view_ip` | **IP Location**. |
| `verifications.view_ocr` | **OCR Validation**. |
| `verifications.view_ubica` | **Social Demographic Information**. |
| `verifications.view_watchlist` | **Watch List**. |
| `revalidations.view` | **Identity Revalidations**, inside the validation detail. |
| `revalidations.list` | List on the **Revalidations** screen. |

## Revalidations

![Revalidations list](./assets/revalidations.png)

| Permission | What it allows | Requires |
|---|---|---|
| `revalidations.view` | Open **Revalidations** and view revalidations in the detail of a validation. | — |
| `revalidations.list` | View the list of revalidations. | `revalidations.view` |

## Fraud prevention

![Fraud prevention, with Add document, Show inactive, Edit and Deactivate](./assets/fraud-prevention.png)

| Permission | What it allows | Requires |
|---|---|---|
| `fraud_prevention.view` | Open **Fraud prevention**. | — |
| `fraud_prevention.list` | View the list of fraud prevention records. | `fraud_prevention.view` |
| `fraud_prevention.show_inactive` | Also show inactive records with the **Show inactive** switch. | `fraud_prevention.list` |
| `fraud_prevention.create` | Add a record with **Add document**. | `fraud_prevention.list` |
| `fraud_prevention.update` | Edit a record with **Edit**. | `fraud_prevention.list` |
| `fraud_prevention.deactivate` | Deactivate a record with **Deactivate**, in the **Actions** column. | `fraud_prevention.list` |

In the group, these permissions are in the **Fraud prevention** module.

![Fraud prevention module of a group, with the deactivate permission](./assets/group-module-fraud.png)

## Analytics

![Analytics, with the Overview and Funnel & Drop-offs tabs](./assets/analytics.png)

| Permission | What it allows | Requires |
|---|---|---|
| `analytics.view` | Open **Analytics** and view the company's overview: total validations, approvals, rejections and trends. | — |
| `analytics.view_funnel` | View the **Funnel & Drop-offs** tab, with progress through each step, drop-offs and retries. | `analytics.view` |

## Customization

| Permission | What it allows | Requires |
|---|---|---|
| `customization.view` | Open **Customization**, in the **Administration** menu. | — |
| `customization.save` | Save and reset the customization. | `customization.view` |
| `customization.section_texts` | Change the texts of the verification process on the **Texts** tab. | `customization.view` |
| `customization.section_branding` | Change the branding, such as the logo, on the **Branding** tab. | `customization.view` |
| `customization.section_theme` | Change the colors, typography and design on the **Theme** tab. | `customization.view` |
| `customization.section_components` | Change components such as buttons, the step indicator and error messages on the **Components** tab. | `customization.view` |
| `customization.section_ui` | Change the layout, alignment, visual aids and confirmations on the **UI** tab. | `customization.view` |

To modify and save a **Customization** section, the group needs `customization.view`, `customization.save` and the permission for that section.

## Company administration

These permissions give access to the **Company administration** tabs: **Security**, **Permissions**, **Automatic Notifications** and **Security alerts**.

| Permission | What it allows | Requires |
|---|---|---|
| `client_admin.view` | Open **Company administration**, in the **Administration** menu. | — |
| `client_admin.security` | View the **Security** tab and the two-step verification status of the users. | `client_admin.view` |
| `client_admin.require_mfa` | Require two-step verification for a user in the company with **Require MFA**. | `client_admin.security` |
| `client_admin.permissions` | View the **Permissions** tab and the company's groups. | `client_admin.view` |
| `client_admin.edit_permissions` | Save permissions assigned directly to a user. | `client_admin.permissions` |
| `client_admin.manage_groups` | Create groups and change their name, description and permissions. | `client_admin.permissions` |
| `client_admin.assign_group_members` | Add or remove users from a group. | `client_admin.permissions` |
| `client_admin.delete_group` | Delete a group. Its members lose that group's permissions. | `client_admin.permissions` |
| `client_admin.notifications` | View the **Automatic Notifications** tab. | `client_admin.view` |
| `client_admin.edit_notifications` | Save a contract's automatic notifications. | `client_admin.notifications` |
| `client_admin.security_alert_emails` | View the **Security alerts** tab and its recipients. | `client_admin.view` |
| `client_admin.edit_security_alert_emails` | Change the security alert recipients. | `client_admin.security_alert_emails` |

![Security tab, where two-step verification is required](./assets/security.png)

Assign **Company administration** permissions only to people who need to manage the company's security, permissions or notifications.
