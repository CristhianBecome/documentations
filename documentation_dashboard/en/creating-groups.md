# 3. Creating groups

A group brings permissions together and grants them to the users who belong to it. This way, several people receive the same set of permissions.

## View the groups

1. In the top bar, open **Administration** and choose **Company administration**.
2. Open the **Permissions** tab.

Each group shows its name, its description, how many permissions it has and how many users belong to it. **Configure** and **Delete** are on the right of each group.

![Permissions tab with the company's groups](./assets/permissions.png)

Click **Show users** under a group to see who belongs to it without opening it.

![List of groups with the users of one group expanded](./assets/permissions-users.png)

## Create a group

1. On the **Permissions** tab, click **New group**.
2. Enter the **Name**. It is required, allows up to 80 characters, and cannot repeat the name of another group in the company, even if that group was deleted.
3. If you want, enter a **Description** of up to 255 characters.
4. Select the group's permissions. The list shows only the permissions your account can assign.
5. Click **Create group**.

![New group form with the name, the description and the list of modules](./assets/group-new.png)

> The group is created first. Then you can add its users.

To choose permissions:

1. In the **Modules** column, click the module you want to review. For example, **Verifications**.
2. Check the box of each permission you want to include. To include every permission in the module, check **Select all**.
3. To find a specific permission, type its name or part of its description in **Find a permission…**. A sentence under each permission explains what it allows.
4. Turn on **Selected only** to review only the permissions you have already selected.

The checkbox next to each module in the **Modules** column also selects or clears all of its permissions.

![Verifications module selected, with the list of its permissions](./assets/group-module-verifications.png)

## Permissions that depend on others

Some permissions need others to work. For example, downloading a validation as PDF requires being able to open its detail.

- When you select a permission, the permissions it requires are selected too.
- When you remove a permission, the permissions that depend on it are removed too.
- Click the name of a permission to see, in the **Relations** panel, which permissions it requires and which ones it enables.

In the image, selecting `verifications.download_pdf` also selected `verifications.detail`, `verifications.list` and `verifications.view`. The notice above the list says so.

![download_pdf permission selected, with its requirements selected and the Relations panel](./assets/group-dependency.png)

The **Requires** column in [Permissions you can assign from a group](group-permissions.md) shows which permission each one depends on.

## Add users to the group

1. After creating the group, open the **Users** tab. For an existing group, open it with **Configure** and go to the same tab.
2. Check the people you want to add. To find someone, type in **Search**.
3. To remove someone from the group, uncheck their box.
4. Click **Save**.

![Users tab of a group, with two users checked and another one available](./assets/group-users.png)

**Also in** appears under a user when they also belong to another group.

### Users who can belong to a group

- You can add the company's active regular users who have access to the dashboard.
- You cannot add your own account.
- A user can belong to several groups and receives the permissions of all of them.
- Inactive members are removed from the group when you save the users.

## Edit a group

1. On the **Permissions** tab, click **Configure** next to the group.
2. On the group's **Permissions** tab, change the name, the description or the permissions.
3. Click **Save**. To discard the changes, click **Reset**.

![Existing group open on the Permissions tab](./assets/group-permissions.png)

## Delete a group

1. On the **Permissions** tab, click **Delete** next to the group. You can also use **Delete** inside the group, at the top right.
2. Review the notice and click **Delete** to confirm, or **Cancel** to keep the group.

![Confirmation notice for deleting a group](./assets/group-delete.png)

When you delete a group, its members lose the permissions they received from it.

Creating and editing groups requires `client_admin.manage_groups`. Changing their users requires `client_admin.assign_group_members`. Deleting them requires `client_admin.delete_group`.

## How a user's permissions change

- **In no group:** the user keeps the initial permissions of their role.
- **In one or more groups:** the user has the permissions of those groups. Initial permissions that are not included in their groups stop applying. Include in the group the initial permissions the user should keep.
- **With permissions assigned directly:** those permissions are added to the permissions of their groups.
- **After leaving all their groups:** the user gets back the initial permissions of their role, together with the permissions assigned directly.

Permission changes are saved immediately, but each user may take up to 5 minutes to see them. To see them sooner, the user can sign out and sign in again.

## Things to keep in mind

- A group can only include permissions that your account has.
- If a user in a group should keep access to their validations and revalidations, include those permissions in the group.
- The name of a deleted group cannot be used again.
- Assign **Company administration** permissions only to people who need to manage the company's security, permissions or notifications.
