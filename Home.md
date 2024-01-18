staging: https://flaredown-staging-webapp-749110b0a96e.herokuapp.com/

New accounts created in the last month: https://data.heroku.com/dataclips/rkziqoqfowqlcggqjpooyfvozzva
`select count(*) from public.users where created_at > 'now'::timestamp - '1 month'::interval;`

Logins in the last month: https://data.heroku.com/dataclips/zlfykfedmvadblpqgfdbugiccryy
`select count(*) from public.users where Current_sign_in_at > 'now'::timestamp - '1 month'::interval;`



We use to have more metrics on https://heapanalytics.com but it seems to have disabled the free tier for us - ask [@compwron](https://github.com/compwron) or [@lmerriam](https://github.com/lmerriam) for info