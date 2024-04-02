## Authoritative info

**Field**: `field_authoritative_info`

This field has been hidden from use. There are plans to use it at some point in the near future, so it was not removed completely.

To bring this field back, enable it in the following display modes:

- Form display: `default`
- Form display: `section_5`
- View display: `default`
- View display: `section_5`


>[!NOTE]
>The code to display the field is still in the twig template, it won't render anything until the field is made visible in config

To show the number of authoritative records on the _metadata metrics report_:

1. go to the reports page in  page manager, `/admin/structure/page_manager/manage/user_reports/general`
2. go to _content_ in the panel variant
3. add the block `bc_dc_authoritative_records` to the `card group` region
4. in the settings, give it the class `card`
5. click update and save

Export config and deploy


