## Information schedule

The information schedule is managed by fields on a term in the _Information schedule_ vocabulary. Because ARCS, ORCS and Special schedules all use numeric values with different starting points, custom code was introduced to generate the numeric code for a data set's information schedule.

There is a text field called `field_schedule_code` that gets it's value from custom code. The custom code looks for the field `field_schedule_number`. If there is a value it gets added to `field_schedule_code`. If a term does not have a schedule number, it is ignored. If unusual patterns arise in information schedule codes, the first thing to check is terms that have `field_schedule_number` that shouldn't.

You can find the code at `html/modules/custom/bc_dc/bc_dc.module`.

>**Note**: for information on how the information schedule is put together, see Working with taxonomies > Information schedule (`node/53`) in the data catalogue documentation.
`
