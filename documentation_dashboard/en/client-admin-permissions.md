# 1. Client administrator permissions and screens

As a client administrator, you can view your company's validations and revalidations, manage fraud prevention, view analytics, customize the verification process, and manage your company's security, permissions and notifications.

The top bar shows **Validations**, **Revalidations**, **Fraud prevention**, **Analytics** and **Administration**. **Administration** contains **Customization** and **Company administration**.

## Validations

**Validations** shows the list of your company's validations. The eye icon in the **View** column opens the validation detail.

![Client administrator's Validations list](./assets/verifications.png)

The detail shows the basic information, the verification flags and the media files. **Download**, at the top right, downloads the validation as a PDF when it has files available.

![Validation detail, with the Download button at the top right](./assets/verification-detail.png)

| Permission | What it allows |
|---|---|
| `verifications.view` | Open **Validations**. |
| `verifications.list` | View the list of validations. |
| `verifications.detail` | Open the detail of a validation. |
| `verifications.download_pdf` | Download a validation as PDF from its detail. |
| `verifications.export_pdf` | Export a validation as PDF. |
| `verifications.view_media` | View the validation's images. |
| `verifications.view_document_reasons` | View the reasons related to the document. |
| `verifications.view_gps` | View the GPS location. |
| `verifications.view_ip` | View the IP address validation. |
| `verifications.view_user_agent` | View the device and browser information. |
| `verifications.view_ocr` | View the document reading validation. |
| `verifications.view_ubica` | View the sociodemographic information. |
| `verifications.view_watchlist` | View matches on restricted lists. |
| `verifications.view_timeline` | View the process timeline. |

### Information that depends on the contract with Become

Some permissions show information that depends on the contract with Become. Even if you have the permission, that information does not appear in the validation detail if the contract does not include it.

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

**Revalidations** shows the people in your company who verify again and the result of each revalidation.

![Revalidations list](./assets/revalidations.png)

| Permission | What it allows |
|---|---|
| `revalidations.view` | Open **Revalidations**. |
| `revalidations.list` | View the list of revalidations. |

## Fraud prevention

**Fraud prevention** shows the registered documents. **Add document** is at the top right. The **Show inactive** switch is next to the company. In the **Actions** column, **Edit** changes a record and **Deactivate** removes it from the list of active records.

![Fraud prevention screen, with Add document, Show inactive, Edit and Deactivate](./assets/fraud-prevention.png)

To deactivate a record:

1. In the **Actions** column, click **Deactivate** next to the record.
2. In the **Deactivate document** window, click **Deactivate** to confirm, or **Cancel** to keep it active.

The deactivated record no longer appears in the list. To see it, turn on **Show inactive**.

| Permission | What it allows |
|---|---|
| `fraud_prevention.view` | Open **Fraud prevention**. |
| `fraud_prevention.list` | View the fraud prevention list. |
| `fraud_prevention.show_inactive` | Show inactive records. |
| `fraud_prevention.create` | Add a record. |
| `fraud_prevention.update` | Edit a record. |
| `fraud_prevention.deactivate` | Deactivate a record. |

## Analytics

**Analytics** shows your company's total validations, how many were approved and rejected, and how they change over time. The **Funnel & Drop-offs** tab shows progress through each step of the process.

![Analytics screen, with the Overview and Funnel & Drop-offs tabs](./assets/analytics.png)

| Permission | What it allows |
|---|---|
| `analytics.view` | Open **Analytics** and view your company's overview. |
| `analytics.view_funnel` | View the **Funnel & Drop-offs** tab. |

## Customization

To open it, go to **Administration** and choose **Customization**, as shown in the menu on the [introduction](roles-and-permissions.md) page. There you change the texts, logo, colors and layout of each contract's verification flow.

| Permission | What it allows |
|---|---|
| `customization.view` | Open **Customization**. |
| `customization.save` | Save and reset the customization. |
| `customization.section_texts` | Change the texts. |
| `customization.section_branding` | Change the branding. |
| `customization.section_theme` | Change the theme. |
| `customization.section_components` | Change the components. |
| `customization.section_ui` | Change the layout. |

## Company administration

To open it, go to **Administration** and choose **Company administration**.

### Security

The **Security** tab shows your company's users, whether they have set up two-step verification, and whether it is required for them. In the **Actions** column, **Require MFA** makes two-step verification mandatory for that user.

![Security tab, with the two-step verification status of each user](./assets/security.png)

### Permissions

The **Permissions** tab shows your company's groups. Here you create groups, change their permissions and add users. The steps are in [Creating groups](creating-groups.md).

![Permissions tab, with the list of groups](./assets/permissions.png)

### Automatic Notifications

The **Automatic Notifications** tab defines, for each contract, where each notification is sent and what it includes. Changes apply when you click **Save notifications**.

![Automatic Notifications tab, with the notification address and the Save notifications button](./assets/notifications.png)

### Security alerts

The **Security alerts** tab shows the email addresses that are notified when a transaction of your company raises a security alert. You can add up to 10 addresses. Changes apply when you click **Save**.

![Security alerts tab, with the recipient addresses and the Save button](./assets/security-alerts.png)

### Company administration permissions

| Permission | What it allows |
|---|---|
| `client_admin.view` | Open **Company administration**. |
| `client_admin.security` | View the **Security** tab. |
| `client_admin.require_mfa` | Require two-step verification for a user. |
| `client_admin.permissions` | View the **Permissions** tab and its groups. |
| `client_admin.edit_permissions` | Save permissions assigned directly to a user. |
| `client_admin.manage_groups` | Create and edit groups. |
| `client_admin.assign_group_members` | Add or remove users from a group. |
| `client_admin.delete_group` | Delete a group. |
| `client_admin.notifications` | View the **Automatic Notifications** tab. |
| `client_admin.edit_notifications` | Save the automatic notifications. |
| `client_admin.security_alert_emails` | View the **Security alerts** tab. |
| `client_admin.edit_security_alert_emails` | Save the security alert recipients. |
