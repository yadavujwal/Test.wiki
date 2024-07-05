This SQL query is performing an INSERT operation into a table named PROV_FEED_TKN_LOAD. Let’s break down the query:

Table and Columns:
The query inserts data into the PROV_FEED_TKN_LOAD table.
The columns being populated are: PROVN_ROST_ID, DGTL_WLLT_PROVD_ID, PYMT_ACCT_ID, TOKN_NB, TKN_EXP_DT, CURR_PROVN_STS_CD, PYMT_ACCT_VSBL_IN, TWC_FIELD, UPDT_TS, UPDT_USR_ID, CUST_FACE_ACCT_NB, DGTL_DVC_PROVN_LAT_LON_NB, DGTL_DVC_IP_AD_TX, SEC_ELE_ID, and TOKN_ROST_ID.
Source Data:
The data comes from a join between two tables: tkndtl and acctdtl.
The tkndtl table provides columns like provn_rqst_id, dgtl_wllt_provd_id, tokn_nb, and curr_provn_sts_cd.
The acctdtl table provides the pymt_acct_id column.
Conditions:
The query filters records based on certain conditions:
tokn_nb must not be null.
curr_provn_sts_cd must match a specified list of statuses.
updt_ts falls within a specified date range.
The difference between pymt_acct_id in tkndtl and acctdtl must be calculated.
The difference between TOKN_ROST_INTE_ORG_PMT_EMLN_ID in tkndtl and TOKN_ROST_INTE_ORG_PMT_EMLN_ID in tkrid must be calculated.
The dgtl_dvc_id in dvedt1 must match tkndtl.dqtl_dvc_id.