# Google Ads MCP server

Connect Google Ads to Claude, ChatGPT, Cursor and any other MCP client with the hosted Jepto MCP server. Ask about campaigns, ad groups, keywords, search terms, Performance Max asset groups and Shopping products in plain English.

```
https://mcp.jepto.com
```

There's nothing to install: Jepto hosts the server and you sign in with OAuth. Your Google Ads data comes from the Google Ads account you've connected in Jepto, with the same 24 metrics and 135 dimensions you get in Jepto Reports and Data Chat. [Connection steps for each client](https://github.com/jepto/mcp#connect) are in the main README.

## What you can ask

- "Which campaigns had the highest cost per conversion last week?"
- "Show search terms with spend over $100 and no conversions in the last 30 days."
- "What's ROAS by campaign type this month?"
- "Which Performance Max asset groups drove the most conversion value last month?"
- "Compare CTR and avg. CPC by device for my brand campaign over the last 14 days."

You don't need to name fields or tools. The assistant looks up the fields below with `analytics_schema` and runs the query with `analytics_query`.

## Actions

Besides reading data, the Jepto MCP can make changes in Google Ads. Every action shows a preview first, and nothing changes until you confirm it in the chat.

| Action | What it does |
|---|---|
| `googleAdsPauseCampaign` | Pause campaigns. Ad delivery stops immediately. |
| `googleAdsEnableCampaign` | Re-enable paused campaigns. Ad delivery resumes immediately. |

`actions_list` returns the current catalog and `actions_execute` runs an action after you confirm it.

## Example query

This is the kind of `analytics_query` call an assistant makes for you. Field names are the same as in Jepto Reports and Data Chat.

```json
{
  "clientId": "<clientId from client_list>",
  "measures": [
    "googleAds.spend",
    "googleAds.conversions",
    "googleAds.costPerConversion"
  ],
  "dimensions": [
    "googleAds.campaignName"
  ],
  "dateRange": [
    "last30days"
  ],
  "order": {
    "googleAds.spend": "desc"
  },
  "limit": 10
}
```

## Fields

159 fields (24 metrics, 135 dimensions), from version 1.11.0 of the Jepto data model. `schema.json` in this folder has the same list in machine-readable form.

### Metrics

| Field | Label | Aggregation | Format | Description |
|---|---|---|---|---|
| `googleAds.clicks` | Clicks | SUM |  | Number of clicks on your ads during the reporting period. |
| `googleAds.impressions` | Impressions | SUM |  | Number of times your ads were shown, including repeat views by the same person. |
| `googleAds.spend` | Cost (spend) | SUM | Currency | Total amount spent on your ads during the reporting period, in your account currency. |
| `googleAds.ctr` | CTR | Calculated: Clicks ÷ Impressions | Percentage | Click-through rate: clicks divided by impressions, shown as a percentage. |
| `googleAds.cpm` | CPM | Calculated: (Cost (spend) ÷ Impressions) × 1,000 | Currency | Average cost per 1,000 impressions: spend divided by impressions (×1,000), in account currency. |
| `googleAds.cpc` | CPC | Calculated: Cost (spend) ÷ Clicks | Currency | Average cost per click: spend divided by clicks, in account currency. |
| `googleAds.averageCpc` | Average CPC | Calculated: Cost (spend) ÷ Clicks | Currency | Average cost per click: spend divided by clicks, in your account currency. |
| `googleAds.costPerConversion` | Cost per conversion (CPA) | Calculated: Cost (spend) ÷ Conversions | Currency | Average spend for each conversion: spend divided by the number of conversion events. |
| `googleAds.conversionValue` | Conversion value | SUM | Currency | Total value attributed to conversion events (e.g. revenue from purchases) during the reporting period. |
| `googleAds.roas` | ROAS | Calculated: Conversion value ÷ Cost (spend) | Decimal (×) | Return on ad spend: conversion value divided by spend. |
| `googleAds.viewThroughConversions` | View-through conversions | SUM |  | Conversions recorded when a user saw (but did not click) your ad and later converted. |
| `googleAds.conversions` | Conversions | SUM |  | Number of completed conversion actions you are measuring (e.g. purchases, sign-ups, leads). |
| `googleAds.conversionRate` | Conversion rate | Calculated: Conversions ÷ Clicks | Percentage | Percentage of clicks that resulted in a conversion: conversions ÷ clicks. |
| `googleAds.searchImpressionShare` | Search impression share | AVG | Percentage | Impressions your Search ads received, as a share of the impressions they were eligible to get. |
| `googleAds.searchTopImpressionShare` | Search top impression share | AVG | Percentage | Share of eligible impressions where your ad showed anywhere above the organic search results. |
| `googleAds.searchAbsoluteTopImpressionShare` | Search abs. top impression share | AVG | Percentage | Share of eligible impressions where your ad showed as the very first ad above the organic search results. |
| `googleAds.searchClickShare` | Search click share | AVG | Percentage | Clicks your Search ads received, as a share of the clicks they could have received. |
| `googleAds.searchBudgetLostImpressionShare` | Search budget lost IS | AVG | Percentage | Share of eligible Search impressions your ads missed because the budget ran out. |
| `googleAds.searchRankLostImpressionShare` | Search rank lost IS | AVG | Percentage | Share of eligible Search impressions your ads missed because of low Ad Rank. |
| `googleAds.allConversions` | All conv. | SUM |  | Every conversion counted, including actions not set as primary. The Conversions column counts primary actions only. |
| `googleAds.allConversionsValue` | All conv. value | SUM | Currency | Value of every conversion counted, including actions not set as primary. |
| `googleAds.phoneCalls` | Phone calls | SUM |  | Calls people made by tapping or dialling the phone number shown on your ads and call assets. Not available by search term, keyword, device, hour or conversion action. |
| `googleAds.phoneImpressions` | Phone impr. | SUM |  | Times the phone number on your ads and call assets was shown. Not available by search term, keyword, device, hour or conversion action. |
| `googleAds.phoneThroughRate` | PTR | Calculated: Phone calls ÷ Phone impr. | Percentage | Phone-through rate: phone calls divided by the times your phone number was shown, as a percentage. |

### Dimensions

| Field | Label | Type | Description |
|---|---|---|---|
| `googleAds.date` | Date | string | Date when the ad metrics were recorded. |
| `googleAds.adNetworkType` | Ad network | string | Ad network where your ads were shown (e.g. Google Search, Display Network, YouTube). |
| `googleAds.campaignId` | Campaign ID | number | Unique ID for the campaign. Stays the same when the campaign is renamed. |
| `googleAds.device` | Device | string | Device type on which the ad was shown (mobile, desktop, tablet). |
| `googleAds.campaignName` | Campaign | string | Name of the ad campaign. |
| `googleAds.campaignStatus` | Campaign status | string | Current delivery status of the campaign (enabled, paused, or removed). |
| `googleAds.campaignServingStatus` | Campaign serving status | string | Serving status of the campaign indicating why it may not be delivering (e.g. ended, pending, serving). |
| `googleAds.advertisingChannelType` | Campaign type | string | Campaign type that determines where ads can appear (e.g. Search, Display, Shopping, Video). |
| `googleAds.advertisingChannelSubType` | Campaign sub-type | string | Sub-type of the campaign (e.g. Search Standard, Shopping Smart). |
| `googleAds.campaignBudgetId` | Campaign budget ID | number | Unique identifier for the campaign budget in Google Ads. |
| `googleAds.campaignBudgetName` | Campaign budget name | string | Name of the budget shared across campaigns. |
| `googleAds.campaignBudgetAmountMicros` | Campaign daily budget | number | Daily budget for the campaign, in the account's currency. |
| `googleAds.campaignBudgetTotalAmountMicros` | Campaign total budget | number | Total lifetime budget for the campaign, in the account's currency. |
| `googleAds.campaignBudgetType` | Campaign budget type | string | The type of budget strategy used for the campaign (e.g., daily, shared). |
| `googleAds.campaignBudgetPeriod` | Campaign budget period | string | Time period the campaign budget covers (e.g. daily, monthly). |
| `googleAds.campaignBudgetExplicitlyShared` | Shared budget | boolean | Whether the budget is explicitly shared across multiple campaigns. |
| `googleAds.campaignCriterionId` | Campaign criterion ID | number | Unique identifier for the campaign-level targeting criterion in Google Ads. |
| `googleAds.campaignCriterionType` | Campaign criterion type | string | Type of targeting criterion applied at the campaign level (e.g. location, keyword). |
| `googleAds.campaignCriterionNegative` | Negative criterion | boolean | Whether the criterion is excluded (negative targeting) at the campaign level. |
| `googleAds.biddingStrategyId` | Bidding strategy ID | number | Unique identifier for the campaign's bidding strategy in Google Ads. |
| `googleAds.biddingStrategyName` | Bidding strategy name | string | Name of the bidding strategy applied to this campaign. |
| `googleAds.biddingStrategyType` | Portfolio bid strategy type | string | Type of the portfolio bid strategy, from the account's shared bid strategies. Empty or no rows when campaigns use their own strategy. For each campaign's strategy, see Bid strategy type (campaignBiddingStrategyType). |
| `googleAds.adGroupId` | Ad group ID | number | Unique identifier for the ad group. |
| `googleAds.adGroupName` | Ad group | string | Name of the ad group. |
| `googleAds.adGroupStatus` | Ad group status | string | Current delivery status of the ad group (enabled, paused, or removed). |
| `googleAds.adGroupType` | Ad group type | string | Type of ad group (e.g. Standard, Dynamic Search Ads, Shopping). |
| `googleAds.keywordId` | Keyword ID | number | Unique identifier for the keyword in Google Ads. |
| `googleAds.keywordText` | Keyword | string | The keyword phrase that triggered your ad. |
| `googleAds.keywordMatchType` | Match type | string | How closely the keyword must match the user's search (Broad, Phrase, or Exact). |
| `googleAds.keywordStatus` | Keyword status | string | Current delivery status of the keyword (enabled, paused, or removed). |
| `googleAds.keywordNegative` | Negative keyword | boolean | Whether the keyword is excluded as a negative keyword. |
| `googleAds.searchTerm` | Search term | string | The actual search query entered by a user that triggered your ad. |
| `googleAds.searchTermStatus` | Search term status | string | Whether the search term is included or excluded in your targeting. |
| `googleAds.adStatus` | Ad status | string | Current delivery status of the ad (enabled, paused, or removed). |
| `googleAds.adFinalUrls` | Final URLs | string | Landing page addresses set on the ad. When the ad has more than one, they are listed separated by semicolons. |
| `googleAds.adId` | Ad ID | number | Unique identifier for the ad. |
| `googleAds.adName` | Ad | string | Name of the ad. |
| `googleAds.adType` | Ad type | string | Format of the ad (e.g. Responsive Search Ad, Responsive Display Ad). |
| `googleAds.adGroupAssetFieldType` | Asset field type | string | Type of asset associated with the ad group (e.g. headline, image, description). |
| `googleAds.adGroupAssetStatus` | Asset status | string | Delivery status of the ad group asset (enabled, paused, or removed). |
| `googleAds.assetId` | Asset ID | number | Unique identifier for the asset in Google Ads. |
| `googleAds.assetName` | Asset name | string | Name of the asset (e.g. image, headline, video). |
| `googleAds.assetType` | Asset type | string | Type of the asset (e.g. image, text, video, call to action). |
| `googleAds.assetGroupId` | Asset group ID | number | Unique identifier for the asset group in Google Ads. |
| `googleAds.assetGroupName` | Asset group name | string | Name of the asset group within a Performance Max campaign. |
| `googleAds.assetGroupStatus` | Asset group status | string | Delivery status of the asset group (enabled, paused, or removed). |
| `googleAds.assetGroupListingGroupFilterType` | Listing group filter type | string | Type of listing group filter applied to this asset group (e.g. Subdivision, Unit). |
| `googleAds.merchantId` | Merchant ID | number | Unique identifier for the Google Merchant Center account. |
| `googleAds.storeCode` | Store code | string | Store identifier for local inventory ad reporting. |
| `googleAds.offerId` | Offer ID | string | Product offer ID from Google Merchant Center. |
| `googleAds.productTitle` | Product title | string | Title of the product as listed in Google Merchant Center. |
| `googleAds.productBrand` | Product brand | string | Brand of the product as listed in Google Merchant Center. |
| `googleAds.productCategoryLevel1` | Product category (L1) | string | Top-level product category (e.g. Apparel, Electronics). |
| `googleAds.productCategoryLevel2` | Product category (L2) | string | Second-level product category breakdown (e.g. Shirts within Apparel). |
| `googleAds.productTypeL1` | Product type (L1) | string | Top-level custom product type label used for product segmentation. |
| `googleAds.productTypeL2` | Product type (L2) | string | Second-level custom product type label. |
| `googleAds.unexpandedFinalUrl` | Landing page URL | string | Landing page URL set on the ad, before Google expands it. Ad spend by landing page uses this URL. |
| `googleAds.detailPlacement` | Placement | string | Specific website or app where your Display ad was shown. |
| `googleAds.displayKeywordText` | Display keyword | string | Keyword used to target Display Network placements. |
| `googleAds.ageRangeType` | Age range | string | Age range of users targeted or who saw your ads (e.g. 18–24, 25–34). Search, Display and Video campaigns only; Performance Max has no age or gender report. Show age and gender in separate tables. |
| `googleAds.genderType` | Gender | string | Gender of users targeted or who saw your ads. Search, Display and Video campaigns only; Performance Max has no age or gender report. Show age and gender in separate tables. |
| `googleAds.countryCriterionId` | Country criterion ID | number | Numeric code identifying the targeted country in Google Ads. |
| `googleAds.userLocationCountryCriterionId` | User location country ID | number | Numeric code identifying the country where the user was physically located when the ad was shown. |
| `googleAds.performanceMaxPlacementDisplayName` | Performance Max placement name | string | Display name of the placement where your Performance Max ad appeared. |
| `googleAds.performanceMaxPlacement` | Performance Max placement | string | URL or app where your Performance Max ad was shown. |
| `googleAds.performanceMaxPlacementType` | Performance Max placement type | string | Type of placement for Performance Max (e.g. website, YouTube, app). |
| `googleAds.customerId` | Account ID | number | Unique identifier for the Google Ads account (customer ID). |
| `googleAds.customerDescriptiveName` | Account name | string | Name of the Google Ads account. |
| `googleAds.customerCurrencyCode` | Account currency | string | Currency used by the Google Ads account. |
| `googleAds.customerTimeZone` | Account time zone | string | Time zone configured for the Google Ads account. |
| `googleAds.conversionActionName` | Conversion action | string | Name of the conversion action that recorded the conversion. Only works with conversion columns, not with clicks, impressions or cost. |
| `googleAds.conversionActionCategory` | Conversion category | string | Category of the conversion action, such as purchase, lead or phone call. Only works with conversion columns. |
| `googleAds.campaignBiddingStrategyType` | Bid strategy type | string | Bid strategy the campaign uses, such as Target CPA, Maximize conversions or Manual CPC. Set for both standard and portfolio strategies. |
| `googleAds.campaignTargetCpa` | Target CPA | number | Target cost per conversion set on a Target CPA campaign, in the account currency. Empty for portfolio strategies. Set only on Target CPA campaigns; for Maximize conversions use Target CPA (Maximize conversions), for portfolio strategies use Portfolio target CPA. |
| `googleAds.campaignMaxConversionsTargetCpa` | Target CPA (Maximize conversions) | number | Optional target cost per conversion set on a Maximize conversions campaign, in the account currency. |
| `googleAds.campaignTargetRoas` | Target ROAS | number | Target return on ad spend set on a Target ROAS campaign: conversion value divided by cost (3.5 means 350%). |
| `googleAds.campaignMaxConversionValueTargetRoas` | Target ROAS (Maximize conversion value) | number | Optional target return on ad spend set on a Maximize conversion value campaign: conversion value divided by cost. |
| `googleAds.campaignTargetImpressionShareLocation` | Target impression share location | string | Where on the results page a Target impression share campaign aims to show: anywhere, top or absolute top. |
| `googleAds.campaignTargetImpressionShareFraction` | Target impression share | number | Share of eligible auctions a Target impression share campaign aims to appear in. Shown as a percentage. |
| `googleAds.campaignTargetImpressionShareMaxCpc` | Max. CPC bid limit | number | Highest cost per click a Target impression share campaign may bid, in the account currency. |
| `googleAds.biddingStrategyTargetCpa` | Portfolio target CPA | number | Target cost per conversion set on a portfolio Target CPA strategy, in the account currency. |
| `googleAds.biddingStrategyMaxConversionsTargetCpa` | Portfolio target CPA (Maximize conversions) | number | Target cost per conversion set on a portfolio Maximize conversions strategy, in the account currency. |
| `googleAds.biddingStrategyMaxConversionValueTargetRoas` | Portfolio target ROAS (Maximize conversion value) | number | Target return on ad spend set on a portfolio Maximize conversion value strategy: conversion value divided by cost. |
| `googleAds.accessibleBiddingStrategyName` | Bid strategy name (incl. manager-owned) | string | Name of the bid strategy the campaign uses, including portfolio strategies owned by the manager account. |
| `googleAds.accessibleBiddingStrategyType` | Portfolio bid strategy type (incl. manager-owned) | string | Type of the bid strategy the campaign uses, including portfolio strategies owned by the manager account. |
| `googleAds.biddingStrategyTargetRoas` | Portfolio target ROAS | number | Target return on ad spend set on a portfolio Target ROAS strategy: conversion value divided by cost. |
| `googleAds.campaignCriterionKeywordText` | Campaign keyword | string | Keyword text set at campaign level. Campaign-level keywords are negative keywords that block the whole campaign. |
| `googleAds.campaignCriterionKeywordMatchType` | Campaign keyword match type | string | Match type of a campaign-level keyword: broad, phrase or exact. |
| `googleAds.sharedSetId` | Shared list ID | number | Unique ID of a shared list, such as a negative keyword list. |
| `googleAds.sharedSetName` | Shared list name | string | Name of a shared list in the shared library, such as a negative keyword list or placement exclusion list. |
| `googleAds.sharedSetType` | Shared list type | string | What the shared list holds, such as negative keywords or negative placements. |
| `googleAds.sharedSetStatus` | Shared list status | string | Whether the shared list is enabled or removed. |
| `googleAds.sharedSetMemberCount` | Shared list size | number | Number of keywords or placements in the shared list. |
| `googleAds.sharedSetReferenceCount` | Campaigns using list | number | Number of campaigns the shared list is applied to. |
| `googleAds.sharedCriterionKeywordText` | Shared list keyword | string | Keyword text inside a shared negative keyword list. |
| `googleAds.sharedCriterionKeywordMatchType` | Shared list keyword match type | string | Match type of a keyword in a shared negative keyword list. |
| `googleAds.sharedCriterionType` | Shared list item type | string | Kind of item in the shared list, such as keyword or placement. |
| `googleAds.campaignSharedSetStatus` | Shared list link status | string | Whether the shared list is currently applied to the campaign. |
| `googleAds.customerAssetFieldType` | Account asset type | string | Type of asset linked at account level (for example sitelink, call or callout). |
| `googleAds.customerAssetStatus` | Account asset link status | string | Whether the account-level asset link is enabled or removed. |
| `googleAds.campaignAssetFieldType` | Campaign asset type | string | Type of asset linked to the campaign (for example sitelink, call or callout). |
| `googleAds.campaignAssetStatus` | Campaign asset link status | string | Whether the campaign-level asset link is enabled, paused or removed. |
| `googleAds.assetApprovalStatus` | Asset approval status | string | Google Ads policy approval status of the asset. |
| `googleAds.assetReviewStatus` | Asset review status | string | Google Ads policy review status of the asset. |
| `googleAds.assetText` | Asset text | string | Text content of a text asset, such as a headline or description. |
| `googleAds.sitelinkText` | Sitelink text | string | Link text shown for a sitelink asset. |
| `googleAds.hourOfDay` | Hour of day | number | Hour of the day (0 to 23) in which the ad activity happened. |
| `googleAds.dayOfWeek` | Day of week | string | Day of the week in which the ad activity happened (for example Monday). |
| `googleAds.adScheduleDayOfWeek` | Ad schedule day | string | Day of the week in an ad schedule rule (for example Monday). |
| `googleAds.adScheduleStartHour` | Ad schedule start hour | number | Start hour (0 to 23) of an ad schedule rule. |
| `googleAds.adScheduleEndHour` | Ad schedule end hour | number | End hour (0 to 24) of an ad schedule rule. |
| `googleAds.campaignCriterionBidModifier` | Bid adjustment | number | Bid modifier applied to the campaign criterion. 1 means no change. |
| `googleAds.qualityScore` | Quality score | number | Keyword quality score from 1 to 10, shown once Google Ads has enough data. Current value; not available by date in Google Ads. Search keywords only. |
| `googleAds.creativeQualityScore` | Ad relevance | string | How relevant the ad is to the keyword (below average, average or above average). |
| `googleAds.postClickQualityScore` | Landing page experience | string | Landing page experience rating for the keyword (below average, average or above average). |
| `googleAds.searchPredictedCtr` | Expected CTR | string | Predicted click-through rate for the keyword in search (below average, average or above average). |
| `googleAds.adStrength` | Ad strength | string | Google Ads rating of a responsive search ad's strength (for example poor, average, good or excellent). |
| `googleAds.rsaHeadlines` | Headlines | string | Headlines of a responsive search ad, separated by semicolons. A pinned headline shows its position in brackets. Filters match the joined text. |
| `googleAds.rsaDescriptions` | Descriptions | string | Descriptions of a responsive search ad, separated by semicolons. A pinned description shows its position in brackets. Filters match the joined text. |
| `googleAds.rsaPath1` | Display path 1 | string | First display path text of a responsive search ad. |
| `googleAds.rsaPath2` | Display path 2 | string | Second display path text of a responsive search ad. |
| `googleAds.assetPerformanceLabel` | Asset performance | string | Performance label of an asset used in an ad (for example best, good, low or learning). |
| `googleAds.adAssetFieldType` | Ad asset type | string | Type of asset used in the ad (for example headline, description or image). |
| `googleAds.adAssetPinnedField` | Pinned position | string | Position where the asset is pinned in the ad. Blank when not pinned. |
| `googleAds.adAssetEnabled` | Ad asset enabled | boolean | Whether the asset is enabled in the ad. |
| `googleAds.campaignTargetGoogleSearch` | Targets Google Search | boolean | Whether the campaign serves on Google Search. |
| `googleAds.campaignTargetSearchNetwork` | Targets search partners | boolean | Whether the campaign serves on the Google Search Partners network. |
| `googleAds.campaignTargetContentNetwork` | Targets Display Network | boolean | Whether the campaign serves on the Display Network. |
| `googleAds.geoTargetRegion` | Region | string | Region where the ad was shown, by name. |
| `googleAds.geoTargetCity` | City | string | City of the user's location or area of interest that triggered the ad, as Google's full name (for example 'Sydney,New South Wales,Australia'). |
| `googleAds.geoTargetMostSpecificLocation` | Location | string | Most specific location where the ad was shown, by name (city, region or country). |
| `googleAds.geoTargetCountry` | Country | string | Country where the ad was shown, by name. |
| `googleAds.geoTargetPostalCode` | Postcode | string | Postcode where the ad was shown, by name. |
| `googleAds.geoLocationType` | Location type | string | Whether the location is where the user was (location of presence) or an area they searched for or showed interest in (area of interest). |
| `googleAds.campaignLocationTarget` | Targeted location | string | Location targeted by the campaign, by name. With measures, shows performance per targeted location. |

## Cross-platform fields

`unified.*` fields add Google Ads to totals across all your ad platforms, so one question can cover Google Ads, Meta, Microsoft, LinkedIn and TikTok together.

| Unified field | Label | From |
|---|---|---|
| `unified.spend` | Spend | `googleAds.spend` |
| `unified.impressions` | Impressions | `googleAds.impressions` |
| `unified.clicks` | Clicks | `googleAds.clicks` |
| `unified.ctr` | CTR | `googleAds.ctr` |
| `unified.cpm` | CPM | `googleAds.cpm` |
| `unified.cpc` | CPC | `googleAds.cpc` |
| `unified.conversions` | Conversions | `googleAds.conversions` |
| `unified.costPerConversion` | Cost per conversion | `googleAds.costPerConversion` |
| `unified.viewThroughConversions` | View-through conversions | `googleAds.viewThroughConversions` |
| `unified.conversionValue` | Conversion value | `googleAds.conversionValue` |
| `unified.roas` | ROAS | `googleAds.roas` |
| `unified.date` | Date | `googleAds.date` |
| `unified.campaignName` | Campaign | `googleAds.campaignName` |
| `unified.campaignId` | Campaign ID | `googleAds.campaignId` |
| `unified.adGroupName` | Ad group | `googleAds.adGroupName` |
| `unified.adGroupId` | Ad group ID | `googleAds.adGroupId` |
| `unified.adName` | Ad | `googleAds.adName` |
| `unified.adId` | Ad ID | `googleAds.adId` |
| `unified.placement` | Placement | `googleAds.adNetworkType` |
| `unified.device` | Device | `googleAds.device` |

## Links

- [Google Ads on jepto.com](https://www.jepto.com/data-sources/google-ads)
- [Jepto MCP README](https://github.com/jepto/mcp): connecting, tools, security
- [Data Model](https://www.jepto.com/help/data-model)
- [Connect a data source](https://www.jepto.com/help/connect-a-data-source)

<sub>Generated from the Jepto data model by jepto-datamodel-schema/scripts/build_source_pages.py. Don't edit by hand.</sub>
