# MARC queries

## Identifying records that are suppressed but where status is not deleted

This query extracts the character at position 6 of the leader, which is actually the '05' position since the first position is position number '00'. This character indicates 'record status'. The query also joins MARC data from Source Record Storage to instance data from Inventory. Then it filters to records where record status is not 'd' ('Deleted') and where discovery suppress is TRUE.

```
SELECT
    sm.srs_id,
    substring(sm."content", 6, 1) AS ldr_d,
    ie.discovery_suppress
FROM
    srs_marctab sm
    LEFT JOIN folio_reporting.instance_ext AS ie ON sm.instance_hrid = ie.instance_hrid
WHERE
    sm.field = '000'
AND
    substring(sm."content", 6, 1) != 'd'
AND
    ie.discovery_suppress IS TRUE;
```

## Example snippet 2