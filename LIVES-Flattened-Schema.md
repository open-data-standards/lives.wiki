##Simplified LIVES Schema
This document represents a simplified and optional alternative to the original multi-table LIVES schema. It is backwards-compatible with the original LIVES schema for restaurant inspection data.
### Why an additional schema?
In many cases, it may be simpler to provide a single data file for LIVES instead of the more complicated multi-file zip bundle specified by the original specification. While the multi-table schema more closely replicates the normalized database tables that would represent the data, it is:
* More difficult for non-experts to analyze using tools like Excel, since it requires doing joins or lookups between different tables to relate the data
* More difficult for developers to make use of via download, since they must either load the data into a database to perform joins on, or perform them in memory
* More difficult for developers to use via an API, since it requires multiple API calls to simulate joins
* More difficult to maintain, since it requires the creation of multiple data files and bundling them together into a zip file

####Links
* [Original LIVES standard](http://www.yelp.com/healthscores)
* Sample data based on San Francisco’s LIVES feed
* Mapping template

####Differences from the original LIVES Schema
* The three key data files - Businesses, Inspections, and Violations, are combined into one dataset
* Dates are formatted as [ISO8601](https://en.wikipedia.org/wiki/ISO_8601) dates, instead of YYYYMMDD dates
* Field names have been prepended with their original table name. For example “name” from the “Businesses” table is now “business_name”
* The “business_id” fields from the Inspections and Violations tables are repetitive and removed
(The [“Score Legend” table](http://www.yelp.com/healthscores#legend) has been omitted for simplicity. Instead of providing a legend, specify the result via the “inspection_result” field
* Scores can now fall into one of three scoring methods - “graded”, “cumulative”, or “unscored”
####Important Notes
* All of the columns associated with the listing of violations are optional. If a data provider does not collect or does not wish to provide details of violations, those columns can be blank or omitted
  * If the data provider includes violations then the dataset will have one record for each violation and the associated inspection and business information will be duplicated for each violation, but can be differentiated by their business_ids and inspection_ids. Any inspection that resulted in no violations can be represented as a single row for the inspection with blank data in the violations fields.
  * If violations are not included then the dataset will have one record for each inspection and the associated business information will be duplicated for each inspection
* Additional fields beyond those required by the schema may be included in your data file, but they must not override field names that are part of the schema.

####Feed Information
Along with your data file, the following metadata must be provided. It should be provided as a single line CSV as long as it has these fields. This is the same as the “Feed Information” file from the original spec, minus the feed_date, and with some additional metadata:


####Data File Schema

