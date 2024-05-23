GCNotify has three modes: Test, Teams, and Prod.

During development, you may want to use Test or Teams mode, depending on what you are doing. Prod should always be in production mode.

The settings for `message_gcnotify.settings:mode` are ignored by the config.

## Test and Dev

The mode will be whatever you set it to in the UI.

The prod API key should be removed from the vault on Test and Dev. See [this issue](https://github.com/bcgov/MFIN-Data-Catalogue/issues/307). This will ensure that even if someone switches the mode to Prod in the UI, no unintended messages will be sent to users.

## Prod

The prod key should be stored in the vault.

The mode for Prod is hardcoded in `settings.php`. See [this issue](https://github.com/bcgov/MFIN-Data-Catalogue/issues/307).

In the UI, changing the mode will have no effect as it is overridden. It is recommended that the UI be set to Prod to avoid confusion, but it has no effect on functionality.
