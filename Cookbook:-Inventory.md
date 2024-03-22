SELECT 
    holdings_record.id AS holdings_record_id,
    jsonb_extract_path_text(holdings_record.jsonb, 'sourceId') :: UUID AS record_source_id,
    jsonb_extract_path_text(holdings_records_source.jsonb, 'name') AS record_source_name,
    jsonb_extract_path_text(holdings_records_source.jsonb, 'source') AS record_source_source,
    jsonb_extract_path_text(holdings_record.jsonb, '_version') :: INTEGER AS version,
    COALESCE(jsonb_extract_path_text(holdings_record.jsonb, 'discoverySuppress') :: BOOLEAN, FALSE) AS discovery_suppress,
    jsonb_extract_path_text(holdings_record.jsonb, 'metadata', 'createdDate') :: TIMESTAMPTZ AS created_date,
    jsonb_extract_path_text(holdings_record.jsonb, 'metadata', 'updatedDate') :: TIMESTAMPTZ AS updated_date,
    jsonb_extract_path_text(holdings_record.jsonb, 'metadata', 'createdByUserId') :: UUID AS created_by_user_id,
    jsonb_extract_path_text(holdings_record.jsonb, 'metadata', 'updatedByUserId') :: UUID AS updated_by_user_id
FROM 
    folio_inventory.holdings_record
    LEFT JOIN folio_inventory.holdings_records_source ON holdings_records_source.id = jsonb_extract_path_text(holdings_record.jsonb, 'sourceId') :: UUID