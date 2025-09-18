# Appwrite Functions Schedule Timezone

This environment variable allows you to specify the timezone for scheduled function executions. By default, Appwrite uses UTC for all schedule (cron) expressions. Setting this variable will cause all function schedules to be interpreted in the specified timezone.

## Usage

Set the environment variable in your deployment (e.g., in your `.env` file or Docker environment):

```
APPWRITE_FUNCTIONS_SCHEDULE_TIMEZONE=Asia/Shanghai
```

Supported values are any valid [PHP timezone identifiers](https://www.php.net/manual/en/timezones.php), such as `UTC`, `America/New_York`, `Europe/Berlin`, etc.

## Effect

- All scheduled function executions (cron) will be parsed and triggered according to the specified timezone.
- If not set, the default is `UTC` (current behavior).

## Example

If you set:

```
APPWRITE_FUNCTIONS_SCHEDULE_TIMEZONE=Asia/Shanghai
```

A cron schedule of `0 9 * * *` will trigger at 9:00 AM Shanghai time, not UTC.

## Notes

- Changing this value will affect all scheduled functions globally.
- Make sure your schedule expressions are written for the intended timezone.
