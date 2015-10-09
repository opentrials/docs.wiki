# Notes from clinicaltrials.gov

Full data model - [link](https://github.com/okfn/opentrials-clinicaltrailsgov-data/blob/master/MODEL.md).

## Notes about fields

### overall_status

Trials status is an enumerable field. Only one value from the list can be used:

- recruitment_status_enum
    - Active, not recruiting
    - Completed
    - Enrolling by invitation
    - Not yet recruiting
    - Recruiting
    - Suspended
    - Terminated
    - Withdrawn
- expanded_access_status_enum
    - Available
    - No longer available
    - Temporarily not available
    - Approved for marketing
- redacted_record_status_enum
    - Withheld

### phase

Trials phase is an enumerable field. Only one value from the list can be used:

- N/A
- Phase 0
- Phase 1
- Phase 1/Phase 2
- Phase 2
- Phase 2/Phase 3
- Phase 3
- Phase 4