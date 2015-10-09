# Notes from clinicaltrials.gov

Full data model - [link](https://github.com/okfn/opentrials-clinicaltrailsgov-data/blob/master/MODEL.md).

## Field list

```
# Plain value fields

download_date = scrapy.Field()
link_text = scrapy.Field()
url = scrapy.Field()
org_study_id = scrapy.Field()
nct_id = scrapy.Field()
brief_title = scrapy.Field()
acronym = scrapy.Field()
official_title = scrapy.Field()
source = scrapy.Field()
brief_summary = scrapy.Field()
detailed_description = scrapy.Field()
overall_status = scrapy.Field()
why_stopped = scrapy.Field()
start_date = scrapy.Field()
completion_date = scrapy.Field()
primary_completion_date = scrapy.Field()
phase = scrapy.Field()
study_type = scrapy.Field()
study_design = scrapy.Field()
target_duration = scrapy.Field()
number_of_arms = scrapy.Field()
number_of_groups = scrapy.Field()
enrollment = scrapy.Field()
biospec_retention = scrapy.Field()
biospec_descr = scrapy.Field()
verification_date = scrapy.Field()
lastchanged_date = scrapy.Field()
firstreceived_date = scrapy.Field()
is_fda_regulated = scrapy.Field()
is_section_801 = scrapy.Field()
has_expanded_access = scrapy.Field()

# Dict value fields

oversight_info = scrapy.Field()
eligibility = scrapy.Field()
overall_official = scrapy.Field()
overall_contact = scrapy.Field()
overall_contact_backup = scrapy.Field()
responsible_party = scrapy.Field()
clinical_results = scrapy.Field()
condition_browse = scrapy.Field()
intervention_browse = scrapy.Field()

# List value fields

secondary_ids = scrapy.Field()
nct_aliases = scrapy.Field()
sponsors = scrapy.Field()
primary_outcomes = scrapy.Field()
secondary_outcomes = scrapy.Field()
other_outcomes = scrapy.Field()
conditions = scrapy.Field()
arm_groups = scrapy.Field()
interventions = scrapy.Field()
locations = scrapy.Field()
location_countries = scrapy.Field()
removed_countries = scrapy.Field()
link = scrapy.Field()
reference = scrapy.Field()
results_reference = scrapy.Field()
keywords = scrapy.Field()
```

## Notes about fields

There are some amount of fields with enumerable type. For those fields (marked as enum) only one value from the list can be used.

### overall_status (enum)

- recruitment_status (enum)
    - Active, not recruiting
    - Completed
    - Enrolling by invitation
    - Not yet recruiting
    - Recruiting
    - Suspended
    - Terminated
    - Withdrawn
- expanded_access_status (enum)
    - Available
    - No longer available
    - Temporarily not available
    - Approved for marketing
- redacted_record_status (enum)
    - Withheld

### phase (enum)

- N/A
- Phase 0
- Phase 1
- Phase 1/Phase 2
- Phase 2
- Phase 2/Phase 3
- Phase 3
- Phase 4

### study_type (enum)

- Expanded Access
- Interventional
- N/A
- Observational
- Observational [Patient Registry]

### study_design (string)

Trial study design is a free text string, not enum! Example:
> Allocation: Randomized, Endpoint Classification: Safety Study, Intervention Model: Parallel Assignment, Masking: Single Blind (Subject), Primary Purpose: Treatment

### biospec_retention (enum)

- None Retained
- Samples With DNA
- Samples Without DNA

## Other notes

### yes_no (enum)

- Yeas
- No