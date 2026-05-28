## Governance context

This data product employs **row-level segments** to manage access to sensitive information. Given the presence of PII in certain columns, such as delivery addresses and customer IDs, segments will be defined to ensure that only authorized user groups can access specific slices of data. The governance mode for this product is **mixed**, as it combines row-level access control with potential data masking for sensitive dimensions.

## Sample user groups & YAML

### Sample User Groups
User groups will be created in DataOS to manage access to this data product. Below is a YAML example for defining segments and user groups:

```yaml
segments:
  - name: warehouse_performance_segment
    sql: "{TABLE}.district = 'Portland'"
    meta:
      secure:
        user_groups:
          includes:
            - warehouse_performance_users

user_groups:
  warehouse_performance_users:
    api_scopes:
      - read
    includes:
      - users:id:warehouse_ops_user_1
      - users:id:warehouse_ops_user_2
```

## Suggested mode

`mixed`

## Role names (reuse in user_groups + segments)

`warehouse_performance_users`, `inventory_management_users`, `shipment_tracking_users`
