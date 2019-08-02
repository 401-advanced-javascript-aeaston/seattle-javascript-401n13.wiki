RBAC is a secure method of restricting account access to authorized users. This method enables account owners to add users and assign roles. Each role has specific permissions that Rackspace has defined. RBAC enables users to perform actions based on the scope of their assigned roles.

Account owner - The account owner is the primary contact for the account and has full permissions to execute all capabilities for every product available. Each account has a single account owner.

Account user - The account user is a user who has been added by the account owner and has been assigned to specific product or account roles.

The account owner is the only user who can perform the following actions:

Create new users, modify existing users, and delete users.
Make changes to contacts, including the billing contact.

The term role describes the level of access that is associated with a user’s account. RBAC limits risk by ensuring that users do not have access to features that extend beyond their areas of expertise or responsibility.

RBAC has the following multiple-product roles:

Full Access - The Full Access role has permissions to create, read, update, and delete resources within multiple designated products.

Read-only Access - The Read-only Access role has permissions to view resources within multiple designated products.

RBAC has the following custom roles:

Product:admin - The Product Admin role has permissions to create, read, update, and delete resources for the designated product.

Product:creator - The Product Creator role has permissions to create, read, and update resources for the designated product. This role cannot delete a resource. All destructive actions are prohibited.

Product:observer - The Product Observer role has permissions to read given resources for the designated product. This role is read-only.

Assign the following account roles to the users who manage your Rackspace customer account:

Billing:admin - The Billing Admin role has permissions to create, read, update, and delete billing and payment resources for the designated product.

Billing:observer - The Billing Observer role has permissions to read billing and payment resources for the designated product. This role is read-only.

Contact types are similar to tags. Using contact types can help account owners manage users. The Cloud Control Panel offers the following contact types:

Primary - This contact type is automatically assigned to the owner of the account. Each account has a single Primary contact.

Billing - This contact type is automatically assigned to the account and populated with the billing address for the account. There is one Billing contact per account. You don’t need to assign a username to the Billing contact.

Administrative - This contact type is assigned to users who primarily handle administrative duties such as billing and payments. Administrative contacts do not receive technical alerts from our automated systems. No specific account implications come with this role. For example, when an administrative user changes their address, the change does not affect the billing address for the account.

Technical - This contact type is assigned to users who primarily perform technical tasks. These users receive monitoring alerts by default.

Implement RBAC when you want to achieve the following results:

Minimize downtime and accidental changes to cloud resources by restricting account access to only a few people.

Help prevent unauthorized access to cloud products by assigning each user their own credentials.

Synchronize cloud product access with the functions of an employee’s job.