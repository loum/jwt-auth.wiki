See the [Django REST Framework JWT project](http://getblimp.github.io/django-rest-framework-jwt/) for more information around token encoding/decoding.

With a Django username and password, we can obtain an encoded token with a POST:

    $ curl -X POST -d "username=<username>&password=<password>" http://<your_server_ip>:8000/api-token-auth/

The token generated will look similar to the following (note the JSON format):
`{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJlbWFpbCI6ImxvdS5tYXJrb3Zza2lAZ21haWwuY29tIiwiZXhwIjoxNDQxNjg1Mjc2LCJ1c2VybmFtZSI6InRlc3RlciJ9.q-36s9mzR8GsnPCBcVStWoqdyY7fBCtt3OR4You1TJY"}`

The base64 encoded string features cryptographic signature with the default [HS256](https://en.wikipedia.org/wiki/SHA-2) (HMAC using SHA-256) hash algorithm.  This type of cryptographic signature is based on a computed hash value generated from the Django `settings.SECRET_KEY` value.