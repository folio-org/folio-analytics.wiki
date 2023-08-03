# MARC queries

## A note about positions in MARC fields like the leader and 008

MARC positions start with '00'. When you want to extract just part of a text value in SQL, though, the first character is said to be at position number 1. When you write your SQL, you will use the `substring()` function, but you have to add 1 to the normal MARC position numbers to get the correct starting value for your substring. In the examples below, you use the number 6 in the SQL code for the '05' position of the leader, and the number 36 in SQL corresponds to MARC position 35.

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

## Extract language from 008

This query pulls MARC records where the field is 008 and positions 35-37 (which indicate language) match 'eng'. This query uses `LIMIT 100` to get only the first 100 records, but you can remove that if you need all of them. Just be cautious with how large of a query that might be!

```
SELECT
    sm.instance_id,
    sm.field,
    substring(sm.content, 36,3) AS language
FROM
    srs_marctab sm
WHERE
    (sm.field = '008' AND substring(sm.content, 36,3) IN ('eng'))
    LIMIT 100
;
```

## Concatenating across subfields that are split into multiple rows

```
SELECT
    sm.instance_hrid,
    sm.field,
    string_agg('$'::varchar || sm.sf || sm.content, '') AS sf_content
FROM
    srs_marctab as sm
WHERE
    sm.field IN ('336','337','338')
GROUP BY
    sm.instance_hrid,
    sm.field
```

## Identify records where a particular MARC subfield is missing

Note: this is likely to be very slow, since it has to compare the full list of the instances to a list of instances that do have a particular subfield. If the subfield is already mapped to inventory, it's likely faster to use the Inventory tables or derived tables instead.

```
SELECT
    sm1.instance_id,
    sm1.instance_hrid
FROM
    srs_marctab AS sm1
WHERE NOT EXISTS	
    (SELECT 1 FROM srs_marctab AS sm2 WHERE sm1.instance_id = sm2.instance_id AND sm2.field ='245' AND sm2.sf = 'c')
```