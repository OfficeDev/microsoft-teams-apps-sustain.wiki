# Assumptions

The estimate below assumes:
- A user executes challenge acceptance or completion wholly 5 times a week.

# [](/wiki/costestimate#estimated-cost)Estimated cost

IMPORTANT: This is only an estimate, based on the assumptions above. Your actual costs may vary.

Prices were taken from the [Azure Pricing Overview](https://azure.microsoft.com/en-us/pricing/) on 28 July 2022, for the West US region.

Use the [Azure Pricing Calculator](https://azure.com/e/ecf1f0efa694499cb0b6b8ac2b466b5a) to model different service tiers and usage patterns.

<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/v-kynilo/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/v-kynilo/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">

</head>

<body link="#0563C1" vlink="#954F72">



Resource | Tier | Load | Monthly Price
-- | -- | -- | --
AppService (API) | S1 | 1 Core(s), 1.75 GB RAM | $73
AppService (Front-end) | S1 | 1 Core(s), 1.75 GB RAM | $73
Azure SQL Database | Standard | 10 DTUs, 250 GB Storage | $14.72
Storage Accounts | Standard | 100 GB | $21.84
Key Vault | N/A | N/A | Free
**Total** |   |   |**$182.56**



</body>

</html>

# [](/wiki/costestimate#sku-recommendations)SKU recommendations

The recommended SKUs for a production environment are:

- App Service: Standard(S1)
  - Factors that may change the recommended SKUs:
    - If additional instance is needed.
    - If redundancy is needed.
- Azure SQL Database: Standard(S0)
  - Factors that may change the recommended SKUs:
    - Number of challenges.
    - Number of users.
- Storage Accounts: Standard
  - Factors that may change the recommended SKUs:
    - If significant capacity is needed for file uploads (photos).
    - If redundancy is needed.

# [](/wiki/costestimate#estimated-load)Estimated load

- **Data Storage**: 100GB Max
- **App Service**: 100 HTTP Requests per day
- **SQL Database**: 100 MB




































































