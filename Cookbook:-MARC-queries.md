# MARC queries

## Example of parsing '000' to determine if instance is suppressed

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