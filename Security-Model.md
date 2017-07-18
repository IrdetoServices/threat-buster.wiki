The security model is based on the concepts of
* Users
  * Users are related to N Groups
  * Users are related to N tenants
* Tenants - are groups of users who share content
  * Data (like surveys) belongs to tenants (never users)

Django-Guardian is used to add object level permissions to Tenant objects. A signal on tenant checks for users assigned to that tenant and adds them to a group for that tenant.

Permissions on data are enforced by Permissions and Filter classes applied to the views that check the user->tenant->data relationship.