# OpenID Federation object_member Metadata Policy Operator 1.0

This repository contains the "OpenID Federation object_member Metadata Policy Operator" specification, an extension to OpenID Federation 1.1. It defines `object_member`, an additional metadata policy operator for JSON object-valued metadata parameters. The operator uses JSON Pointers to select members of an object and applies metadata policy operators to each selected member. A Superior can therefore restrict or supply individual members, such as `encryption_required` in the OpenID for Verifiable Credential Issuance `credential_response_encryption` parameter, without replacing the whole object.

## Builds

The latest editors' draft can be viewed at
[https://eduperottoni.github.io/openid-federation-object-member-operator/main.html](https://eduperottoni.github.io/openid-federation-object-member-operator/main.html)

Branches can be viewed at
https://eduperottoni.github.io/openid-federation-object-member-operator/{BRANCH-NAME}.html

## Build the HTML

```bash
docker run -v `pwd`:/data danielfett/markdown2rfc openid-federation-object-member-operator-1_0.md
```

or simply `make`.

## Contact

For further information and to get involved, please read [CONTRIBUTING.md](CONTRIBUTING.md), open an issue, or write to the OpenID Connect Working Group list (openid-specs-ab@lists.openid.net).
