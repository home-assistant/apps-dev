- Fix cleanup of removed options (#20)

The cleanup checked for the removed options with bashio::config.exists.
bashio::config reads the validated configuration, from which Supervisor
already drops options that are not in the schema, so the check was
always false and the options were never deleted.

Check the stored options instead, as the developer documentation
describes, and use the non-deprecated bashio::app functions.

Co-authored-by: Claude Fable 5.2 <noreply@anthropic.com>
