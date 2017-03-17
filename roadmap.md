# Project milestones (Roadmap)

## Table of Contents
+ [[Introduction|roadmap#introduction]]
+ [[Milestone 1 - Existing API functionality|roadmap#milestone-1---existing-api-functionality]]
+ [[Milestone 2 - Existing UI functionality |roadmap#milestone-2---existing-ui-functionality]]

## Introduction

Below is a list of project milestones for the GBIF Data Validator tool. Each milestone consists of a list of requirements. Upon completion of a milestone, the product owner and testers will verify that each requirement has been implemented and is working as expected.

### Milestone 1 - Existing API functionality

**Summary**: The tool should cover all existing [API functionality](http://tools.gbif.org/dwca-validator/api.do) that the [Darwin Core Archive Validator (2013)](http://tools.gbif.org/dwca-validator/) currently offers users.

**Due date**: 31 December, 2017

**Requirements**: 

* JSON webservice requirements:
  * The validator exposes a JSON webservice that can be called to validate online archives and will return some basic validation information along with a link to the saved report (HTML report part of Milestone 2) that is stored for one month. 
  * The webservice must support requests with a minimum of these [existing request parameters](http://tools.gbif.org/dwca-validator/api.do): 
    * archiveUrl
    * httpStatusCode
    * ifModifiedSince
    * reportId
  * The JSON response for a validation report must include a minimum of these [existing validation properties](http://tools.gbif.org/dwca-validator/api.do):
    * archiveUrl  
    * online
    * httpStatusCode
    * valid
    * metadata
    * reportId
    * report
    * coreRecords
    * fileRecords (separate count for each file)
  * A JSON response for a not-modified validation must include at least [existing validation properties](http://tools.gbif.org/dwca-validator/api.do):
    * archiveUrl  
    * online
    * httpStatusCode 
* Validation requirements
  * Validate if meta.xml file is valid in accordance with [DwC Text Guidelines](http://rs.tdwg.org/dwc/terms/guides/text/).
  * Validate if metadata file is valid:
    * Support Dublin Core, EML, or GBIF Metadata Profile metadata profiles
    * Validates the file is valid XML 
  * Validate mapping for each file in archive:
    * Mapped to valid concept in latest version of extension registered with GBIF
  * Validate data for each file in archive (up to first 10.000 records in each file):
    * Contains a unique identifier for each record
    * Contains columns with verbatim `null` values
    * Contains columns with line breaking characters (e.g. '\n')
    * Each extension record ID corresponds to an existing core record ID (referential integrity check)

### Milestone 2 - Existing UI functionality 

**Summary**: The tool should cover all existing UI functionality that the [Darwin Core Archive Validator (2013)](http://tools.gbif.org/dwca-validator/home.do) currently offers users.

**Due date**: 17 March, 2017

**Requirements**: 
* Landing (home) page requirements:
  * The page explains what the tool can be used for and how to use it
  * The page allows users to validate a DwC-A via file upload, up to 100MB in size
  * The page allows users to validate a DwC-A by specifying its location online (URL) with no limit in their size. 
* The validation report page requirements:
  * Shows archive source
  * Shows date validated
  * Shows meta.xml file validation results
  * Shows metadata file validation results, with overview of
    * important fields such as title, description, license, contacts, citation, etc.
  * Shows mapping validation results for each archive file, with overview of:
    * which GBIF registered extension the mapping corresponds to
    * which column is the core/ID column
    * which columns were mapped to valid concepts in the latest version of a GBIF registered extension
  * Shows summary for each archive file, with overview of:
    * how many records the file contains
    * how many columns it contains
    * whether all records have the same number of columns or not
    * whether all extension records refer to a core record (referential integrity)
  * Shows referential integrity validation results:
    * between core and extension records
    * between additional ID terms (e.g. each parentNameUsageID has a corresponding acceptedNameUsageID)
  * Visualise first 100 records, showing the complete one-to-many relationship for each record in tabular format
