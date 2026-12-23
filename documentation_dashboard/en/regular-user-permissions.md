# 2. Regular user permissions and screens

A regular user can view the validations and revalidations of their company. As long as the user does not belong to any group, they keep these initial permissions.

In the top bar, a regular user sees **Validations** and **Revalidations**.

## Validations

A regular user sees the list of the company's validations and can open the detail of each one with the eye icon.

![Validations list as seen by a regular user](./assets/user-verifications.png)

From the detail, they can download the validation as a PDF with the **Download** button when it has files available.

![Validation detail as seen by a regular user](./assets/user-verification-detail.png)

Some permissions show information that depends on the contract with Become. Even if the regular user has the permission, that information does not appear if the contract does not include it.

In the image, each permission name is placed in the area of the screen where its information would appear.

![Validation detail as seen by a regular user, with each permission name in the area where its information would appear](./assets/user-verification-detail-permissions.png)

| Permission | Information that depends on the contract with Become |
|---|---|
| `verifications.view_gps` | **GPS Location**. |
| `verifications.view_ip` | **IP Location**. |
| `verifications.view_ocr` | **OCR Validation**. |
| `verifications.view_ubica` | **Social Demographic Information**. |
| `verifications.view_watchlist` | **Watch List**. |
| `revalidations.view` | **Identity Revalidations**, inside the validation detail. |
| `revalidations.list` | List on the **Revalidations** screen. |

## Revalidations

A regular user can also view the company's list of revalidations.

![Revalidations list as seen by a regular user](./assets/user-revalidations.png)

## Initial permissions

| Permission | What it allows |
|---|---|
| `verifications.view` | Open **Validations**. |
| `verifications.list` | View the list of validations. |
| `verifications.detail` | Open the detail of a validation. |
| `verifications.download_pdf` | Download a validation as PDF from its detail. |
| `verifications.export_pdf` | Export a validation as PDF. |
| `verifications.view_media` | View the validation's images. |
| `verifications.view_gps` | View the GPS location. |
| `verifications.view_ip` | View the IP address validation. |
| `verifications.view_user_agent` | View the device and browser information. |
| `verifications.view_ocr` | View the document reading validation. |
| `verifications.view_ubica` | View the sociodemographic information. |
| `verifications.view_watchlist` | View matches on restricted lists. |
| `verifications.view_timeline` | View the process timeline. |
| `revalidations.view` | Open **Revalidations**. |
| `revalidations.list` | View the list of revalidations. |

With these initial permissions, a regular user has no access to **Fraud prevention**, **Analytics**, **Customization** or **Company administration**. They also cannot view the reasons related to the document.

You can grant them those permissions through a group. See [Creating groups](creating-groups.md) and [Permissions you can assign from a group](group-permissions.md).
