## Visibility field on node view of metadata record

The visibility field informs logged in users who can see a metadata record. The options are:

- Public (shows public)
- Authenticated (Government of BC employees)
- Restricted (Office of primary responsibility plus whatever org is selected in `field_visibility` if it is not public or autnenticated)

This logic is currently in code and assumes that the term _Public_ is used for publicly available records and the term _Government of BC employees_ is used for authenticated users.

The problem is, if anyone ever changes any of those term labels, the functionality and style of this field will break.

If either of those terms changes, the preprocessor for the `dc_theme` will need to be updated to match.

A [feature request](https://github.com/bcgov/MFIN-Data-Catalogue/issues/250) has been submitted to have fields in the UI control visibility field display.