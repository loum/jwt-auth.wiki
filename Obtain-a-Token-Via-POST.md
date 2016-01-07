See the [Django REST Framework JWT project](http://getblimp.github.io/django-rest-framework-jwt/) for more information around token encoding/decoding.

# Generate Symmetric Token

With a Django username and password, we can obtain an encoded token with a POST:

    $ curl -X POST -d "username=<username>&password=<password>" http://<your_server_ip>:8000/api-token-auth/

The token generated will look similar to the following (note the JSON format):
`{"token":"eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjoxLCJlbWFpbCI6ImxvdS5tYXJrb3Zza2lAZ21haWwuY29tIiwiZXhwIjoxNDQxNjg1Mjc2LCJ1c2VybmFtZSI6InRlc3RlciJ9.q-36s9mzR8GsnPCBcVStWoqdyY7fBCtt3OR4You1TJY"}`

The base64 encoded string features cryptographic signature with the default [HS256](https://en.wikipedia.org/wiki/SHA-2) (HMAC using SHA-256) hash algorithm.  This type of cryptographic signature is based on a computed hash value generated from the Django `settings.SECRET_KEY` value.

# Verify the Token
Any base64 decoding tool can be used to convert the header and payload (first two sections of the 3-part dot "." delimited token) to plain text.  However, the signature is required to verify the integrity of the data (confirm that no one has tampered with the token).

## Online Tool JWT Verification
[jwt.io](jwt.io) is a handy online JWT decoder tool that can be used to verify the JWT.  Simply cut and paste the generated JWT into the *Encoded* text field.  Under the *Decoded* section, note that the **HEADER** and **PAYLOAD** fields present in plain text.  To verify the signature, ensure that the Algorithm is set to HS256 and enter the `settings.SECRET_KEY` value into the **VERIFY SIGNATURE** text field.  This should trigger a **Signature Verified** message.

## JWT-Auth API
The ``jwt-auth`` application provides an API that accepts a JWT via a POST request:

    $ curl -X POST -H "Content-Type: application/json" -d '{"token":"<TOKEN>"}' http://localhost:8000/api-token-verify/

On success, this call will return a ``HTTP_200_OK`` status code and echo ``<TOKEN>``.
