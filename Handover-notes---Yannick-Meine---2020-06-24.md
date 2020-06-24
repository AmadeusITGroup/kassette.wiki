# Backlog

## Features

### Be able to modify on the fly any content at any step of the workflow

Kassette is a proxy and handles HTTP messages and other pieces of content between different parties.

As a proxy, some data needs to be inspected, but some also needs to be changed. For now, the inspection is full (reading input request, backend response, mock content, etc.), but the alteration is limited and/or not handy in some cases.

The idea would be to have a common, consistent way of changing a piece of data for a given target. 

It would be good to still be able to inspect both the original data and the new one, and just _use_ the new one for the target.

Here are the various pieces of data/paths I identified without elaborated specifications: 

- request from client to proxy
- request from proxy to backend: 
- response from backend to proxy
- response from proxy to client
- client request to file system (debug)
- proxy request to file system (debug)
- backend response to file system (mock)
- mock to response for client

Note that it might not make sense sometimes to be able to change any data, like for instance the request forwarded to a backend: the application is supposed to work as is without Kassette, so only the base URL should have to be changed (that's why only that can be changed for now).

### Handle authentication

I don't know to which extent it is feasible without making any assumption on a specific usage of Kassette.

One thing I could be thinking of is for instance: hide basic authentification header which comes from the client. The client request (and forwarded request) gets dumped on the file system for debug purposes.

### Add support for CORS

For now the configuration hook catches all requests, any method, and that means it's possible to support CORS by adding proper headers when needed, and by "manually" handling pre-flight requests.

But that is cumbersome and a built-in option could be nice as well. Otherwise, at least a good piece of documentation would be good.

## e2e

### Logging

Maybe use [winstonjs/winston](https://github.com/winstonjs/winston) instead for logging, and redefine the strategy: 

- all in one files or still in separate files?
- what metadata to add? (process name, timestamp, etc.)
- how to visualize the logs in a nice way? (a log viewer differentiating the processes would be perfect)

### HTTP clients

For now, I test using Playwright's Chromium browser as the client, to be as close as possible to real situations. However, that is maybe not so valuable and getting rid of it could simplify testing a lot.

On the other hand, maybe some HTTP clients have specific things which we don't think about, and it could be nice to be able to test any client (cURL, Node.js, `request`, `node-fetch`, etc.)

If keeping the browser client, adding a CLI option to be able to run the tests with a non-headless browser and to keep it open at the end for inspection of the network activity could be nice.

### Overhaul

For no e2e testing is based on inversion of control and is not intuitive (compared to a classic test authoring). It is mainly due to historical reasons.

What would be very nice is to change that and instead give to the testing code an API to be able to launch Kassette with a specific configuration, and any number of backends with custom implementations.

Since I am concerned about performance issues then, I would suggest to make it in a way that makes it possible to swap configurations/implementations on the fly: 

- for a backend, just implement a way to override the callback to customize fully the backend, and keep its instance running across tests. Additional backends could still be created on the fly when exceptionally needed, at an extra cost in performances (but it is not happening often)
- for Kassette, maybe implement a way to reload a full configuration. That way, using the API, it would be possible to customize it fully for each test, which would be similar to what's done for the backend

# Architecture

## Main

Below are draw.io diagrams with data embedded in the URLs. You can open them and also choose to create a new diagram based on them.

- [data workflow](https://www.draw.io?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Workflow#R7Vpdl5o6FP01PI6LEBB8HMdp%2B9CZdjn9uPMYISqrSGiIVfvrm0AQQnRkFNS5a3yRnHxA9jlnnx3UgHeL9UeKkvkDCXBkWGawNuDIsCxgQ49%2FCcsmtzguyA0zGgZyUGl4Cv9iaTSldRkGOFUGMkIiFiaq0SdxjH2m2BClZKUOm5JIvWuCZvKOZml48lGEtWE%2Fw4DNc6vnVEZ%2FwuFsXtwZmLJngYrB0pDOUUBWFRO8N%2BAdJYTlV4v1HY4EeAUu%2BbwPe3q3D0ZxzJpMePw%2BHn5LHqaDp5%2BPjwm7fw5%2BODdylT8oWsoN%2B1EoFswfmW0KHChZxgEWS5kGHK7mIcNPCfJF74p7ntvmbBHxFuCX%2BqMV98GU4XXFJB%2F1IyYLzOiGD5G9BWobtbkqfQAK27yCf1%2FakHT7bLtwiQy%2FkOC8AihLAyqhZL25NpxA%2F9JAQQ2oCfJ%2F4Ti4Nqhs59JQ2RpUD8T%2FJcgSMaTBxfkjEZcB8ZeLDIVDmE1ygD9PWgQRwlrANUXR6wpFR0NxhCfLmQFvRVmQbGZS%2FHuJU53XrgPVG8s%2BMo87g7X%2FEqxTQleIiuS9fmQdFVloXhrZQtpUoN0L3jTC61shYzganEPl5ciPUJqGvgofXofsP8GmPcuRzedK12gtmTZrbIpGzLeUz3KK5nO1r5yWtYp5e12TkiX18eFKyhCdYfYSTHIgDgqFtsfTFUc6O%2FxY2CiOEAv%2FqLpul3PlHb6SMGOOfSnqOLUAyXcup1WFWG0l21XW0QItR0ZbJ4u17bZPUDK65hvvSWGeY0yNMRSFs1gEIHc7ptwgMjHkcvlWdizCIBDThxSn4V80yZYSAZOI%2FWQ7dIaGM%2BKWCE1wNOTiYJYpgTsSEZrdF06zz84oezmj6rSwPRfIBzGq0nsnXZg96Nj9diJG9TMwe25fXYNMpynuxMlAd3I7HFPShfUqvijJqTk3Hc8xoCnJwKvimHqpqjNDU4a5AYMaV4Ezc4x%2BXPrQQDK8Gb7ZJ0OO4huguKoIyRNDyet5lrKu2RvAs7GP7v4xTiKh%2ByxzglLx9X38eS8j8aO1j9O0gWLcevPLkkVhjFsUjvVkBJc%2BLgL9aN0ypyuEXurBA5QOKoRe0nvblN6U0e2rYnRdNbbH6fC8nA701xXthh84LvzMs4RfY0XRf4%2B%2FjuJPf9HTMv0dLWlfcd4%2BIQIbBuC1H5vPHoDc%2B2hTGSaVYRchOtihe9641C2yrg2pa1uOqqnaCTGoLOqq8ztUufor0nYI6ayF7f9LF%2FWfxgZnrldu5%2FXK4xmkaKaBBw8VLdH6imnItydYplbJPOhWoo6nrHng9TFv1Fc7Phbhe4m7rMay9CPmGKcJicWR%2Fa1WsCIP26hglmWfFjNnKEte57zjKjoZHKKcLbu4VZ1sdlvQDv%2B%2B9E4iHZGI%2Fvvm2yeRIqlaIRFXlcGnvvI9hVN4s%2FwLWj68%2FCMfvP8H): incomplete
- [e2e](https://www.draw.io?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=Kassette%20e2e%20architecture#R7Vtbk6I4FP41Vu0%2BtAXhIj627Vyqdqeqd3qmtmdftiJEZCcaN8RW59dPIglCQEUF1Cn7pcnJBfjOly8nJ9ixnqarDxTOJ59IgHAHGMGqYw07AJi25fF%2FwrJOLE7PTAwhjQLZaGt4iX4gaTSkdREFKM41ZIRgFs3zRp%2FMZshnORuklCzzzcYE5%2B86h6G8o7E1vPgQo0Kzv6OATRKr52Raf0RROFF3Ng1ZM4WqsTTEExiQZcZkvetYT5QQllxNV08IC%2FAULkm%2F9ztq0wejaMaqdIg%2F%2F3g0l%2F%2F8x8AboebMf%2FaGfz3IUd4gXsgXfsKRGBC4mI86GFF%2BFYqrgcAS0WLF82I%2BRwyJqs1rsrXCjpLFLEDi9iZvt5xEDL3MoS9ql5wt3DZhUyyrxxHGTwQTuulrBRB5Y5%2FbY0bJd5SpcX0Pjca8pgiAehtEGVplTBKQD4hMEaNr3kTWKt8st641lW2ScasrbVCyKUxH2gLOLyTmR%2BAPCvj%2FAeMYMYZKgKZkta4XZAd5gV0GsgdGluvWC%2FJazexLg24XQP8aI6EhMOZSowPM5%2B1cXAbEX0w3KBxCeZS45M%2FRRWF%2FAFZFoL2mgHYKQA%2Bg%2Fx3NgiK5f%2Fv45cvz77WyezxGrl8qIUGvP%2BIsrAdmU%2BM3uDi%2F3QLsj5ghOoMsehM8H%2B11wsstesF0NSeYl3aCeoCMF3ZKyxij1aMIVjgY3DHycuhjvhZEfh5ejhFdv%2FKCoQrfRKHrqOJwla0crlVpFbFXNQa%2FzvTipW0nUVB9Cq4Uf%2FscFpMF9dEeVKT0MkhDxA7HJShQ0dkO92fc65R4V9kowgn5c%2BFhicvlHZ5JJGKgopRKelm2RpvkxWW3bBCmj2R6GlH72kgJNIWRNhxMX%2FwMWhYjvjstK9MS3GnZEC2LgfBV0NLI0bJ3rbx07rxsiJdW07zcUvFbtm4HL4%2Bm2EHquNdNndaZw90G15lmc9EgPobseh5G66Dvh7X2%2FCJ5hFN5bLzAIfn6RpfO%2F4PXf6OZG4JPJXmezyheYPFiBgxDikLISDGDk8TsKvEF8hxWvJ%2BuQpH7644xWfoTSFl3ykeOHg5smC%2ByKbY08FX4n2G35xXZXccuodQvvXblxTi07InSM6IRfztE94ZooO21sETQ9lH9egWtLkWznMbWwlJgvQJXVa7YCCCDBeLyKcnytIQ4CmeCs7yXoNdATNzIh%2FhRVkyjIBDdBxTF0Q842gwl6CRVmI%2FrDDrOkFswHCEs0knhJjtRjWt756AuIumhgnyOTjZvX5oK4rOiD2qhjeV2bTvnbb5z65r9%2FDhkPI5RI75uPnvRtY28NHWNQ8FPqTqlxypnh0c3oCamDfIS4N2olpSkId5HM4g3EMVzMhMJ%2BRvVk3Tu1CEopuu6eR04U2DUKYzTBVZranJtu%2FvqYU7bUQ64SV36haKckh2%2FPHi97SgnnYO1hDmW1c%2BrklULjwCPAvJhjwm6dq81nSqeDNcd9WgxD99s3qxUuXepurBUFc%2FXdxz03rh0qWlZi3QZ%2BRBa0fjcyLyrYvF0v8aVqzXhKh751ytcZqe%2BAGurVGnGu0XVcm5TtbTvGyw9I9m4aB2dF9%2FxxLsezLbPa99vI4teTNcOfhGJVQJytsQaXdfw8jGcXY%2FCavkwpzVxLSY%2BC34%2BIgLsHXXgtxXNXlY1jb2qebo6lmw%2Fb%2FH7HLu2Y0OruQPncrL1ayUbOO74JyUbqL5En062qkfU4E62ZsimDkMbIVtVZTNbkLWSoO%2FOtFaZVuGzw5PX0Mqy1oKmVV1Ar%2B2LLS2adsDJTOtrnO21zDRQJ9NOWz17bayeVZl2XR946V9lWSfyzNSk0dR%2FxNI0zSp8GHhadqX6jgC0sSMoyfLexNKppR9cnR%2BVBS39KYkaSafsyUzjxe3PP5Pm2x%2FRWu9%2BAg%3D%3D)
