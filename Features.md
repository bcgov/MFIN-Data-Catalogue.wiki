## Information schedule

The information schedule is managed by fields on a term in the _Information schedule_ vocabulary.

Each information schedule has its own number, stored in `field_schedule_code`. The value of this field is generated on node save from the values in `field_schedule_number` of the current and all ancestor terms: Empty values are omitted and the remaining are concatenated, separated by hyphens. The code that does this is in `html/modules/custom/bc_dc/bc_dc.module`.

>**Note**: for information on how the information schedule is put together, see Working with taxonomies > Information schedule (`node/53`) in the data catalogue documentation.
`

## Update interval

What do future developers need to know about how this works?

### known issues

The update interval uses a cron task to send a message every Sunday with all the metatata records requiring review within the next 30 days or are overdue. The assumption is that this will never be a high volume of email messages. If messages fail to send, investigate if it is because of a failure of the cron task. A high volume of messages will require a queue worker to be set up.

