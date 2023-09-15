## Information schedule

The information schedule is managed by fields on a term in the _Information schedule_ vocabulary.

Each information schedule has its own number, stored in `field_schedule_code`. The value of this field is generated on node save from the values in `field_schedule_number` of the current and all ancestor terms: Empty values are omitted and the remaining are concatenated, separated by hyphens. The code that does this is in `html/modules/custom/bc_dc/bc_dc.module`.

>**Note**: for information on how the information schedule is put together, see Working with taxonomies > Information schedule (`node/53`) in the data catalogue documentation.
`
