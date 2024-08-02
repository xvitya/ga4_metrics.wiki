```sql
(SELECT value.string_value FROM UNNEST(event_params) WHERE key = 'content_group') = "home"