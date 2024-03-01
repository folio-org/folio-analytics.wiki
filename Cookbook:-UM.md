# User Management

UM reporting includes all reports relating to user management. In this cookbook, some connections and specific SQL statements should be explained.

## Table of Contents
- [1\. Querying user data for statistics](#1-querying-user-data-for-statistics)
- [2\. Querying user data to get user informations](#2-querying-user-data-to-get-user-informations)
    - [2.1\. Users addresses](#21-users-addresses)
    - [2.2\. Users departments](#22-users-departments)
    - [2.3\. Users groups](#23-users-groups)
- [3\. Querying user data to see user permissions](#3-querying-user-data-to-see-user-permissions)


1\. Querying user data for statistics
--------------------


[[top](#user-management)]


2\. Querying user data to get user informations
--------------------
If you want to retrieve user data in FOLIO, you should think carefully about what data you need beforehand. Some categories of a user record can appear multiple times in the FOLIO UI. This is the case, for example, when you enter addresses. You can enter multiple addresses for one user. Such data is stored in an array in FOLIO. If you querying these arrays, it can happen that you get multiple lines as a result for a user record.

Below we will show you some examples of how you can read these arrays. These queries are provided by Metadb as derived tables.


[[top](#user-management)]


2.1\. Users addresses
--------------------
User addresses are stored in arrays because you can enter multiple addresses for one user. 

Example:
```
SELECT
    users.id AS user_id,
    jsonb_extract_path_text(addresses.jsonb, 'id') AS address_id,
    jsonb_extract_path_text(addresses.jsonb, 'countryId') AS address_country_id,
    jsonb_extract_path_text(addresses.jsonb, 'addressLine1') AS address_line_1,
    jsonb_extract_path_text(addresses.jsonb, 'addressLine2') AS address_line_2,
    jsonb_extract_path_text(addresses.jsonb, 'city') AS address_city,
    jsonb_extract_path_text(addresses.jsonb, 'region') AS address_region,
    jsonb_extract_path_text(addresses.jsonb, 'postalCode') AS address_postal_code,
    jsonb_extract_path_text(addresses.jsonb, 'addressTypeId')::uuid AS address_type_id,
    addresstype__t.address_type AS address_type_name,
    addresstype__t.desc AS address_type_description,
    jsonb_extract_path_text(addresses.jsonb, 'primaryAddress')::boolean AS is_primary_address
FROM
    folio_users.users
    CROSS JOIN LATERAL jsonb_array_elements(jsonb_extract_path(jsonb, 'personal', 'addresses')) AS addresses (jsonb)
    LEFT JOIN folio_users.addresstype__t ON addresstype__t.id = jsonb_extract_path_text(addresses.jsonb, 'addressTypeId')::uuid 
```

[[top](#user-management)]


2.2\. users departments
--------------------
Users can be assigned to departments. If you would like to see these users, please use the example below.

Example:
```
WITH departments_array AS (
    SELECT
        users.id AS user_id,
        departments.jsonb #>> '{}' AS department_id,
        departments.ordinality AS department_ordinality
    FROM
        folio_users.users
        CROSS JOIN LATERAL jsonb_array_elements(jsonb_extract_path(jsonb, 'departments')) WITH ORDINALITY AS departments (jsonb)
)
SELECT
    departments_array.user_id,
    departments_array.department_id::uuid,
    departments_array.department_ordinality,
    departments__t.name AS department_name,
    departments__t.code AS department_code
FROM
    departments_array
    LEFT JOIN folio_users.departments__t ON departments__t.id= departments_array.department_id::uuid
```


[[top](#user-management)]

2.3\. Users groups
--------------------
Users can be assigned to groups. If you would like to see these users, please use the example below.

Example:
```
SELECT
    users.id AS user_id,
    users__t.patron_group :: UUID AS group_id,
    groups__t.desc AS group_description,
    groups__t.group AS group_name,
    users__t.active,
    users__t.barcode,
    users__t.enrollment_date,
    users__t.expiration_date,    
    jsonb_extract_path_text(users.jsonb, 'personal', 'lastName') AS user_last_name,
    jsonb_extract_path_text(users.jsonb, 'personal', 'firstName') AS user_first_name,
    jsonb_extract_path_text(users.jsonb, 'personal', 'middleName') AS user_middle_name
FROM
    folio_users.users
    LEFT JOIN folio_users.users__t ON users__t.id = users.id  
    JOIN folio_users.groups__t ON groups__t.id = users__t.patron_group
```

[[top](#user-management)]

3\. Querying user data to see user permissions
--------------------
In FOLIO you can give certain permissions to a user. This is usually done via permission sets. In the following example you can see how you can retrieve these permission sets and who they have been assigned to.

Example:
```
WITH permissions_users AS (
    SELECT
        jsonb_array_elements_text(jsonb->'permissions') AS user_permissions,
        jsonb_extract_path_text(jsonb, 'userId')::uuid AS user_id
    FROM
        folio_permissions.permissions_users
)
SELECT
    permissions.id AS permission_id,
    jsonb_extract_path_text(permissions.jsonb, 'displayName') AS permission_name,
    jsonb_extract_path_text(permissions.jsonb, 'description') AS permission_description,
    users.id AS user_id,
    jsonb_extract_path_text(users.jsonb, 'personal', 'lastName') AS user_lastname,
    jsonb_extract_path_text(users.jsonb, 'personal', 'firstName') AS user_firstname,
    jsonb_extract_path_text(users.jsonb, 'barcode') AS user_barcode,
    jsonb_extract_path_text(users.jsonb, 'username') AS user_username,
    CASE WHEN jsonb_extract_path_text(users.jsonb, 'active')::boolean THEN 'active'
        ELSE 'inactive'
    END AS user_status,
    jsonb_extract_path_text(user_groups.jsonb, 'group') AS user_patron_group,
    jsonb_extract_path_text(users.jsonb, 'expirationDate') AS user_expiration_date
FROM
    folio_permissions.permissions AS permissions
    JOIN permissions_users ON permissions_users.user_permissions = permissions.id::varchar
    LEFT JOIN folio_users.users AS users ON users.id = permissions_users.user_id
    LEFT JOIN folio_users.groups AS user_groups ON user_groups.id = jsonb_extract_path_text(users.jsonb, 'patronGroup')::uuid
ORDER BY
    permission_name,
    permission_description,
    user_lastname
```


[[top](#user-management)]