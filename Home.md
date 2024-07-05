TokenAssuranceLevel represents the assurance level associated with the token provisioning process.
It is derived from a JSON value ($.TKNASULVL) stored in DATA_ELE_VAL_TX within PROV_FEED_EVT_LOAD.
The subquery ensures the most recent TKNASULVL value is selected for the specific event types (TKN-ASSIGN, TKN-ACTIVN, LINK-PROVN) associated with the provisioning request (PROVN_ROST_ID).