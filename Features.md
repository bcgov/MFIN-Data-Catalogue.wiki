## Information schedule

The information schedule is managed by fields on a term in the _Information schedule_ vocabulary. Because ARCS, ORCS and Special schedules all use numeric values with different starting points, custom code was introduced to generate the numeric code for a data set's information schedule.

The custom code looks for certain terms to determine how to build the information schedule number. If any of the following terms change, the code needs to be updated with the new values.

- ORCS
- ARCS

You can find the code at `html/modules/custom/bc_dc/bc_dc.module`.

>**Note**: for information on how the information schedule is put together, see Working with taxonomies > Information schedule (`node/53`) in the data catalogue documentation.
