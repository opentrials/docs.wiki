# Notes from clinicaltrials.gov

Full data model - [link](https://github.com/okfn/opentrials-clinicaltrailsgov-data/blob/master/MODEL.md).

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