Collection of known issues

## Find API call throws 5xx
The get request with https://www-genesis.destatis.de/genesisWS/rest/2020/find/find?username=my_username&password=my_password&term=Abfall&category=all&pagelength=16&language=de throws a server error.
- Michael: Klappt bei mir, eventuell query parameter nicht encodiert?