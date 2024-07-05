TokenExpiryDate reflects the expiration date of a token, derived through the following steps:
First, checking if there's a direct expiry date (DDWA.TKN_EXP_DT).
If not, determining the date based on specific conditions related to DDWA.DGTL_WLLT_PROVD_ID and event types recorded in PROV_FEED_EVT_LOAD.
If no valid date is found, defaults to '0000'.