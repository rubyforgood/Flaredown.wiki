

We have more metrics on https://heapanalytics.com - ask [@compwron](https://github.com/compwron) or [@lmerriam](https://github.com/lmerriam) for info

New accounts created in the last month: https://data.heroku.com/dataclips/rkziqoqfowqlcggqjpooyfvozzva
`select count(*) from public.users where created_at > 'now'::timestamp - '1 month'::interval;`

Logins in the last month: https://data.heroku.com/dataclips/zlfykfedmvadblpqgfdbugiccryy
`select count(*) from public.users where Current_sign_in_at > 'now'::timestamp - '1 month'::interval;`