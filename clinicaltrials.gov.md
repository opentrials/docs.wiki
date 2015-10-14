# Data model of clinicaltrials.gov

Full data model - [link](https://github.com/okfn/opentrials-clinicaltrailsgov-data/blob/master/MODEL.md).

## Field list

```
# Plain value fields

download_date
link_text
url
org_study_id
nct_id
brief_title
acronym
official_title
source
brief_summary
detailed_description
overall_status
why_stopped
start_date
completion_date_actual
completion_date_anticipated
primary_completion_date_actual
primary_completion_date_anticipated
phase
study_type
study_design
target_duration
number_of_arms
number_of_groups
enrollment_actual
enrollment_anticipated
biospec_retention
biospec_descr
verification_date
lastchanged_date
firstreceived_date
is_fda_regulated
is_section_801
has_expanded_access

# Dict value fields

oversight_info
eligibility
overall_contact
overall_contact_backup
responsible_party
clinical_results
condition_browse
intervention_browse

# List value fields

secondary_ids
nct_aliases
sponsors
primary_outcomes
secondary_outcomes
other_outcomes
conditions
arm_groups
interventions
overall_officials
locations
location_countries
removed_countries
links
references
results_references
keywords
```

## Comparison to ideal data model

Full data model - [link](https://github.com/okfn/opentrials-datamodel/blob/master/README.md)

Our ideal data model is a much less comprehensive than clinicaltrials.gov model. We have a really different naming of many of fields. And we do not have many fields existed on clinicaltrials.gov also. But in some core areas like (free field naming):

```
title
sponsors
conditions
eligibility
sample_size
contacts
countries
interventions
outcomes
```
etc there is a base similarity. 

On this iteration of modelling it looks like it's not worth it to map our data model (it will change a lot later) more granularly to the clinicaltrials.gov model. At least before we will have other scraped registry.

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

- Yes
- No