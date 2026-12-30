%%%
title = "OpenID Federation object_member Metadata Policy Operator 1.0 - draft 00"
abbrev = "openid-federation-object-metadata-policy"
ipr = "none"
workgroup = "OpenID Connect Working Group"
keyword = ["openid", "federation", "metadata policy", "JSON Pointer"]
date = 2026-12-30T00:00:00Z

[seriesInfo]
name = "Internet-Draft"
value = "openid-federation-object-member-operator-1_0"
status = "standard"
stream = "IETF"

[[author]]
initials = "E."
surname = "Perottoni"
fullname = "Eduardo Dani Perottoni"
organization = "Universidade Federal de Santa Catarina (UFSC)"
    [author.address]
    email = "edu.perottoni@gmail.com"

[[author]]
initials = "F."
surname = "Schardong"
fullname = "Frederico Schardong"
organization = "Universidade Federal de Santa Catarina (UFSC)"
    [author.address]
    email = "frederico.schardong@ufsc.br"
%%%

.# Abstract

This specification defines `object_member`, an additional OpenID Federation
metadata policy operator for JSON object-valued metadata parameters. The
operator uses JSON Pointers to select object members and applies standard
metadata policy operators to their values.

{mainmatter}

# Introduction {#introduction}

Section 3.1.1 of OpenID Federation [@!OpenID.Federation] defines the
`metadata` Claim as a JSON object keyed by Entity Type Identifier. The metadata
of each Entity Type is a JSON object whose parameters are defined by the
corresponding metadata specification, and some of those parameters have JSON
object values. For example, Section 12.2.4 of [@OpenID4VCI] defines Credential
Issuer metadata parameters such as `credential_response_encryption`,
`batch_credential_issuance`, and `credential_configurations_supported`, which
group related settings in nested objects. The `openid_credential_issuer`
Entity Type defined in [@OpenID.Federation.Wallet] carries these parameters
unchanged in Federation metadata.

The `metadata_policy` Claim addresses individual metadata parameters by name,
as described in Sections 6.1.1 and 6.1.2 of [@!OpenID.Federation]. The
standard operators act on a parameter value as a whole, and Section 6.1.3.1.8
of [@!OpenID.Federation] requires support for object values only for
`essential`. A Superior can therefore require an object-valued parameter to be
present, but it cannot interoperably restrict or supply individual members of
that object. For example, a federation cannot require `encryption_required` to
be `true` in `credential_response_encryption` without replacing the whole
object.

The same limitation affects metadata that groups values by role. Research and
education (R&E) federations based on SAML 2.0 metadata [@SAML2Meta]
distinguish technical, support, administrative, and security contacts, and the
Sirtfi framework [@Sirtfi] relies on each Entity publishing a security contact
[@REFEDS.SecurityContact]. If these roles are conveyed as members of a single
object-valued parameter, a Superior cannot apply policy to an individual role.

This specification defines `object_member`, an additional metadata policy
operator. The
operator selects members of an object-valued parameter with JSON Pointers
[@!RFC6901] and applies metadata policy operators to each selected member. It
takes part in both metadata policy resolution and application, as described
in Sections 6.1.4.1 and 6.1.4.2 of [@!OpenID.Federation].

## Requirements Notation and Conventions

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and "OPTIONAL" in this
document are to be interpreted as described in BCP 14 [@!RFC2119] [@!RFC8174]
when, and only when, they appear in all capitals, as shown here.

## Terminology

This specification uses the terms "Entity", "Entity Configuration", "Entity
Statement", "Entity Type", "Entity Type Identifier", "Immediate Superior",
"Intermediate Entity", "Leaf Entity", "Resolved Metadata", "Subordinate
Statement", "Superior", "Trust Anchor", and "Trust Chain" as defined by
OpenID Federation 1.1 [@!OpenID.Federation], the term "Claim" as defined by
JSON Web Token (JWT) [@RFC7519], and the terms "Credential Issuer" and
"Credential Configuration" as defined by OpenID for Verifiable Credential
Issuance 1.0 [@OpenID4VCI].

This specification also defines the following terms:

Member Policy
: A JSON object containing metadata policy operators that apply to one member
  of an object-valued metadata parameter, selected by a JSON Pointer in an
  `object_member` operand, as defined in (#member-policies).

Absolute Path
: The sequence of decoded JSON Pointer reference tokens from a metadata
  parameter to one of its members, as defined in (#paths).

# The object_member Operator {#operator}

`object_member` is an additional metadata policy operator. When present, the
metadata parameter to which the operator applies MUST be a JSON object. An
absent parameter is processed as described in (#application). The operator value MUST be a
nonempty JSON object. Each key is a pointer as defined in (#paths), and each
value is a Member Policy as defined in (#member-policies).

The following excerpt from a Subordinate Statement constrains the
`credential_response_encryption` parameter, defined in Section 12.2.4 of
[@OpenID4VCI], in the metadata of a Credential Issuer, which uses the
`openid_credential_issuer` Entity Type [@OpenID.Federation.Wallet]. The policy
requires encrypted Credential Responses and limits the key management
algorithms to those accepted by the federation. The pointer
`/encryption_required` selects the `encryption_required` member of the
parameter value.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_response_encryption": {
        "object_member": {
          "/encryption_required": {"value": true},
          "/alg_values_supported": {
            "subset_of": ["ECDH-ES", "ECDH-ES+A128KW", "ECDH-ES+A256KW"]
          }
        }
      }
    }
  },
  "metadata_policy_crit": ["object_member"]
}
~~~
Figure: Example Metadata Policy for `credential_response_encryption`

Given the following `credential_response_encryption` value, the policy
produces the value shown in (#fig-cre-result). The `enc_values_supported`
member, which has no policy, is preserved.

~~~ json
{
  "alg_values_supported": ["RSA-OAEP-256", "ECDH-ES"],
  "enc_values_supported": ["A128GCM", "A256GCM"],
  "encryption_required": false
}
~~~
Figure: Example `credential_response_encryption` Before Applying the Policy

~~~ json
{
  "alg_values_supported": ["ECDH-ES"],
  "enc_values_supported": ["A128GCM", "A256GCM"],
  "encryption_required": true
}
~~~
Figure: Example `credential_response_encryption` After Applying the Policy {#fig-cre-result}

A Subordinate Statement that uses `object_member` MUST list `object_member`
in its `metadata_policy_crit` Claim. A resolver that does not support
`object_member` then rejects the Trust Chain, as required by Sections 3.1.3
and 6.1.3.2 of [@!OpenID.Federation], instead of ignoring the Member Policies.

Section 6.1.3 of [@!OpenID.Federation] requires each operator definition to
specify the following properties. For `object_member`, they are:

* Metadata parameter JSON values: object. Support is mandatory.
* Operator JSON values: object whose member names are JSON Pointers as
  defined in (#paths) and whose member values are Member Policies as defined
  in (#member-policies). Support is mandatory.
* Combination with other operators: in the metadata parameter policy that
  contains `object_member`, MAY be combined with `essential` and MUST NOT be
  combined with any other operator, in an individual or a merged policy. A
  prohibited combination produces a policy error. This restriction applies
  only to the metadata parameter policy; Member Policies MAY contain other
  operators, as described in (#member-policies). When `essential` is combined
  with `object_member`, `essential: true` requires the metadata parameter
  itself to be present after its Member Policies have run.
* Order of application: before `essential`. Because `object_member` cannot be
  combined with `value`, the requirement in Section 6.1.3.2 of
  [@!OpenID.Federation] that value-modifying operators be applied after
  `value` is satisfied.
* Operator value merge: operands from different Subordinate Statements are
  merged path by path, as described in (#resolution). An unsuccessful merge
  of a Member Policy, or a violation of the ancestor rule, produces a policy
  error.

## Member Paths {#paths}

Each pointer MUST use the JSON string representation from Sections 3 and 5 of
[@!RFC6901]. For the outer `object_member`, the pointer starts at the metadata
parameter. For a nested `object_member`, the pointer starts at the member
selected by the enclosing policy. Each decoded reference token identifies one
object member, using exact Unicode code point matching as specified in Section
4 of [@!RFC6901]. The empty pointer and URI fragment representations are
invalid. The pointer `/` selects a member whose name is the empty string.

Pointers traverse only objects. Numeric tokens are object member names. The
token `-`, which Section 4 of [@!RFC6901] uses to refer to a nonexistent array
element, is also an object member name. A pointer can select an array value as
a whole. Traversing into an array or any
other non-object value is a policy error.

The Absolute Path of a member is the sequence of decoded tokens from the
parameter to that member. For a member selected by a nested pointer, the
Absolute Path is the Absolute Path of the enclosing member followed by the
decoded tokens of the nested pointer. For example, `/b` inside a
nested `object_member` at `/a` identifies the same path as the single
pointer `/a/b` at the parameter level.

An Absolute Path is an ancestor of another path if its token sequence is a
proper prefix of the other sequence. For example, `/a` is an ancestor of
`/a/b`. The pointer `/a~1b` selects a distinct root member named `a/b`.

The resolver can compare JSON Pointer paths when merging policies, before
reading the metadata values those paths select.

Pointers select members by exact name. This specification does not define
wildcards or other patterns that select several members at once. For
parameters whose member names are chosen by each Entity, such as the
Credential Configuration identifiers in `credential_configurations_supported`
[@OpenID4VCI], a policy can address a member only by the name the Entity uses.
Such policies are therefore most practical in Subordinate Statements issued by
the Immediate Superior, which knows the metadata of its Subordinate, or in
federations whose profile standardizes the member names.

## Member Policies {#member-policies}

A Member Policy MUST be a nonempty JSON object. Its names MUST be drawn from
the standard operators `value`, `add`, `default`, `one_of`, `subset_of`,
`superset_of`, and `essential`, and from additional operators permitted in
Member Policies as described below. Alternatively, it MUST contain
`object_member` with optional `essential`. A nested `object_member` operand
has the same syntax and validation requirements as the outer operand. Any
other combination with `object_member` is a policy error.

An additional operator, as described in Section 6.1.3.2 of
[@!OpenID.Federation], MAY appear in a Member Policy only if both of the
following conditions hold:

1. The specification that defines the operator explicitly permits its use in
   `object_member` Member Policies and, for that use, specifies the
   properties required by Section 6.1.3 of [@!OpenID.Federation]: the
   supported JSON value types, the operators it may be combined with, its
   order of application, and its operator value merge rule.
2. The operator is listed in `metadata_policy_crit`, as processed under
   Section 6.1.4.1 of [@!OpenID.Federation].

An additional operator that does not meet both conditions is a policy error
when it appears in a Member Policy, even if the resolver understands it. A
resolver that does not understand or cannot process an additional operator
that meets both conditions MUST produce a policy error, as required by
Section 6.1.3.2 of [@!OpenID.Federation].

Within a Member Policy, a resolver MUST support every metadata parameter and
operator JSON value type that Section 6.1.3.1 of [@!OpenID.Federation] lists
for each standard operator, whether that type is marked as mandatory or
optional. Section 6.1.3.1.8 of [@!OpenID.Federation] makes support for object
values OPTIONAL for all standard operators except `essential`. This
specification makes that support mandatory in Member Policies, including
object values in `value` and `default`, and arrays of objects in `add`,
`subset_of`, and `superset_of`. Because `object_member` is always a critical
operator, this uniform set of types ensures that every resolver that
implements this specification reaches the same result for a given Trust
Chain. A selected member or operand whose type is not listed for the operator
is a policy error. The resolver MUST validate operator operands and
combinations even when the selected member is absent. For an additional
operator, the resolver MUST support the types that the operator's
specification defines for Member Policies.

A standard operator has the same semantics for a selected member as it does
for a metadata parameter. The resolver follows the standard rules for
combining and merging standard operators and applies them in the order listed
above. An additional operator follows the combination, order, and merge rules
of its specification. As required by Section 6.1.3.2 of [@!OpenID.Federation],
a value-modifying additional operator is applied after `value`, and a
value-checking one before `essential`. The resolver evaluates `essential` at
ancestor paths as described in (#application).

For JSON value comparisons in Member Policies, implementations MUST use the
equality rules in Section 4.6 of [@!RFC6902]. In particular, comparison of
objects is independent of member order. Where the standard rules leave the
order of a set operation undefined, an intersection retains the order of the
first occurrence of each retained element in the left operand. A union keeps
the first occurrence of each element as encountered in the left operand
followed by the right operand. In a merge, the accumulated policy supplies the
left operand. When applying `subset_of`, the member supplies the left operand.
When applying `add` to a present member, the resolver MUST preserve the existing
array and append only new values, in operand order.

# Policy Resolution {#resolution}

The resolver MUST validate each `object_member` operand before merging it.
Invalid operands, malformed pointers, invalid operator combinations, and
duplicate member names in any object within the operator value MUST produce a
policy error. Member names are compared after JSON escape decoding, as in
Section 2.3 of [@RFC7493]. Decoded strings and member names in the operator
value MUST consist of Unicode scalar values, which excludes the unpaired
surrogates that Section 8.2 of [@RFC8259] permits. A resolver unable to
compare a JSON value according to (#member-policies) MUST produce a policy
error.

The resolver MUST normalize an operand to a mapping from Absolute Paths to
policies before merging or applying it. For each entry, the resolver computes its Absolute
Path as described in (#paths) and records the entry's operators other than
`object_member` at that path.
If the entry contains `object_member`, the resolver repeats the procedure for the
nested operand, using that entry's path as its starting point. An entry that only
contains `object_member` contributes no policy at its own path. If two
entries in one operand contribute operators at the same Absolute
Path, the resolver MUST produce a policy error.

The following policy for the `credential_configurations_supported` parameter
[@OpenID4VCI] has an invalid `object_member` operand. The nested
`/credential_signing_alg_values_supported` entry under `/UniversityDegreeCredential` and
the flat `/UniversityDegreeCredential/credential_signing_alg_values_supported` entry
both resolve to the same Absolute Path.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential": {
            "object_member": {
              "/credential_signing_alg_values_supported": {
                "essential": true
              }
            }
          },
          "/UniversityDegreeCredential/credential_signing_alg_values_supported": {
            "subset_of": ["ES256", "ES384"]
          }
        }
      }
    }
  },
  "metadata_policy_crit": ["object_member"]
}
~~~
Figure: Example of an Invalid Operand with a Duplicate Absolute Path

If a path with a policy is an ancestor of another path with a policy, the
ancestor policy MUST contain only `essential`. The resolver MUST enforce this
rule before and after merging. In the following example, `value` would replace
`/UniversityDegreeCredential/proof_types_supported` with an object containing only the
`attestation` proof type, removing the `jwt` member required by the rule at
`/UniversityDegreeCredential/proof_types_supported/jwt`.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential/proof_types_supported": {
            "value": {
              "attestation": {
                "proof_signing_alg_values_supported": ["ES256"]
              }
            }
          },
          "/UniversityDegreeCredential/proof_types_supported/jwt": {
            "essential": true
          }
        }
      }
    }
  },
  "metadata_policy_crit": ["object_member"]
}
~~~
Figure: Example of an Invalid Operand with an Ancestor Policy Conflict

The resolver processes Subordinate Statements in the order specified in
Section 6.1.4.1 of [@!OpenID.Federation]. When the accumulated policy and the
next Subordinate Statement both use `object_member` for the same Entity Type
and parameter, the resolver MUST merge their normalized operands as follows.

1. Include every Absolute Path occurring in either operand. Paths with the
   same decoded token sequence identify the same member.
2. For a path occurring in both operands, combine the Member Policies using
   the merge rule of each operator, as defined in Section 6.1.3.1 of
   [@!OpenID.Federation] for standard operators and in the defining
   specification for additional operators. Include operators occurring in
   only one Member Policy. If both specify an operator, merge its operands by
   that operator's rule. For example, `essential` merges by logical OR and
   two `value` operands must be equal.
3. Validate the combined paths, combined Member Policies, and the containing
   parameter policy. An unsuccessful operator merge or violation of the
   ancestor rule MUST produce a policy error.

If only one of them uses `object_member` for that parameter, the resolver
copies its normalized operand into the accumulated policy, as Section 6.1.4.1
of [@!OpenID.Federation] requires for operators absent from the accumulated
policy, and then performs the validation in step 3. For example, a Trust
Anchor's `essential` on the parameter combined with an Intermediate Entity's
`object_member` is a valid parameter policy. A Trust Anchor's `value` on the
parameter combined with an Intermediate Entity's `object_member` produces a
policy error.

For example, a Trust Anchor uses a nested `object_member` at
`/UniversityDegreeCredential` to require `/credential_signing_alg_values_supported` and
to limit it to `ES256` and `ES384`. An Intermediate Entity uses the flat
pointer `/UniversityDegreeCredential/credential_signing_alg_values_supported` to limit
the algorithms to `ES256`. The two rules apply to the same member, so the
merged parameter policy contains `essential` and the intersection of the two
`subset_of` operands at that path.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential/credential_signing_alg_values_supported": {
            "subset_of": ["ES256"],
            "essential": true
          }
        }
      }
    }
  }
}
~~~
Figure: Example Merged Policy for `credential_configurations_supported`

(#chain-example) gives a non-normative example of metadata resolution
through a Trust Chain that uses `object_member`.

# Policy Application {#application}

The resolver MUST use the normalized policy from (#resolution). It MUST
produce a policy error if the input parameter is present and is not an object,
or if any object within it, including objects inside arrays, contains
duplicate member names. Decoded strings and member names in the input
parameter MUST consist of Unicode scalar values; otherwise, the resolver MUST
produce a policy error.

For each path with a policy and no descendant path with a policy, the resolver
MUST perform the following steps using the original input object.

1. Walk its decoded tokens. If the parameter or an object member along the path
   is absent, use an absent selected member as input to the Member Policy. If
   a present value must be traversed and is not an object, produce a policy
   error. A `null` value at the selected member also produces a policy error.
2. Apply the Member Policy to that input as specified in (#member-policies).
   Record the resulting member value or absence. In particular, `default`
   can create an absent member, and `value` with a `null` operand removes the
   member. A resulting empty array or empty object counts as present for
   `essential`. Additional requirements on a member's content follow from
   the parameter's metadata specification or federation profile.

The resolver MUST assemble the result from the original object and the
recorded changes. For each resulting value, write it at its path, creating
missing parent objects as needed. If the parameter was absent, create its root
object only if at least one resulting value is written. For each absent
result, remove the selected member if it was present. Preserve other members
and retain existing objects that become empty, including the root.

The resolver MUST then evaluate each `essential` at an ancestor path against
the assembled result. A descendant policy can satisfy its ancestor's
`essential` by creating the object. For example, `default` on an absent child
can create the required parent. An absent parent whose descendant policies
produce no values fails an `essential: true` check at that parent.

On a policy error the resolver MUST discard the pending changes and consider
the Trust Chain invalid as required by Section 6.1.4 of [@!OpenID.Federation].

The following policy for the `credential_configurations_supported` parameter
shows how a default at a descendant path can create a required parent object.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential/format": {"essential": true},
          "/UniversityDegreeCredential/credential_signing_alg_values_supported": {
            "default": ["ES256"]
          },
          "/UniversityDegreeCredential/proof_types_supported/jwt": {
            "essential": true,
            "object_member": {
              "/proof_signing_alg_values_supported": {
                "default": ["ES256"]
              }
            }
          }
        }
      }
    }
  },
  "metadata_policy_crit": ["object_member"]
}
~~~
Figure: Example Metadata Policy with Defaults in `credential_configurations_supported`

An input with the following `credential_configurations_supported` value, in
which format-specific members are omitted, yields the value shown in
(#fig-ccs-result). The `credential_signing_alg_values_supported` member is
present, so its `default` has no effect. The default for
`/UniversityDegreeCredential/proof_types_supported/jwt/proof_signing_alg_values_supported`
creates the missing `proof_types_supported` and `jwt` objects, so the
`essential` check for `/UniversityDegreeCredential/proof_types_supported/jwt` succeeds.
Section 12.2.4 of [@OpenID4VCI] requires `proof_types_supported` when
`cryptographic_binding_methods_supported` is present, so the policy also
supplies metadata the Leaf omitted. If `proof_types_supported` is present as
an array, evaluating that path produces a policy error.

The `essential` rule at `/UniversityDegreeCredential/format` ensures that the defaults
complete an existing Credential Configuration rather than create a new one.
If the input lacks the `UniversityDegreeCredential` member, that check fails and the
resolver produces a policy error.

~~~ json
{
  "UniversityDegreeCredential": {
    "format": "jwt_vc_json",
    "cryptographic_binding_methods_supported": ["did:example"],
    "credential_signing_alg_values_supported": ["ES384"]
  }
}
~~~
Figure: Example `credential_configurations_supported` Before Applying the Policy

~~~ json
{
  "UniversityDegreeCredential": {
    "format": "jwt_vc_json",
    "cryptographic_binding_methods_supported": ["did:example"],
    "credential_signing_alg_values_supported": ["ES384"],
    "proof_types_supported": {
      "jwt": {"proof_signing_alg_values_supported": ["ES256"]}
    }
  }
}
~~~
Figure: Example `credential_configurations_supported` After Applying the Policy {#fig-ccs-result}

# Security Considerations {#security}

Member Policies are part of the metadata policy and are therefore evaluated
during Trust Chain resolution, as required by the Integral Metadata
Enforcement principle in Section 6.1.1 of [@!OpenID.Federation]. As with any
metadata policy, a Member Policy in a Subordinate Statement affects the
subject of the statement and the subject's Subordinates. Superiors SHOULD
scope Member Policies to the intended Entity Types and metadata parameters.
The authority to set a member value comes from the validated Trust Chain.
Verifying properties of the value itself, such as whether the Credential
Endpoint actually supports an advertised algorithm, is an application
concern.

An `essential` rule requires only that the selected member be present after
policy application. As described in (#application), an empty array or empty
object counts as present, consistent with Table 1 in Section 6.1.3.1.8 of
[@!OpenID.Federation], where `subset_of` can produce an empty array that
satisfies `essential`. A policy contributed by an Intermediate Entity, or the
`metadata` Claim of the Immediate Superior, can therefore remove every member
of an object whose presence a Superior requires, for example by applying
`value` with a `null` operand to each member, and the Superior's `essential`
check still succeeds. A Superior that requires specific content SHOULD place
`essential` at the paths of the required members rather than only at their
parent.

Implementations MUST interpret pointer tokens only as keys in the JSON object.
Implementations SHOULD use data structures that isolate these keys from
inherited properties and other host language object behavior, so that a token
such as `__proto__` cannot reach an object prototype. Implementations SHOULD limit pointer
count, token length, Absolute Path length, policy nesting depth, and the size
and depth of input and output values.
If a limit prevents evaluation of a critical operator, the resolver MUST
reject the Trust Chain.

Detecting duplicate member names and unpaired surrogates requires a JSON
parser that reports them at any depth. Many JSON parsers silently keep one of
the duplicate members, as JWT libraries may do for Claim Names under Section 4
of [@RFC7519]; such a parser does not meet the requirements of (#resolution)
and (#application). Rejecting duplicates prevents a resolver and a consumer of
the Resolved Metadata from applying the policy to different values of the
same member.

# IANA Considerations {#iana}

This document requests no IANA actions.

{backmatter}

<reference anchor="OpenID.Federation" target="https://openid.net/specs/openid-federation-1_1.html">
  <front>
    <title>OpenID Federation 1.1</title>
    <author initials="R." surname="Hedberg" fullname="Roland Hedberg"/>
    <author initials="M.B." surname="Jones" fullname="Michael B. Jones" role="editor"/>
    <author initials="G." surname="De Marco" fullname="Giuseppe De Marco"/>
    <author initials="A.Å." surname="Solberg" fullname="Andreas Åkre Solberg"/>
    <author initials="J." surname="Bradley" fullname="John Bradley"/>
    <author initials="V." surname="Dzhuvinov" fullname="Vladimir Dzhuvinov"/>
    <date day="5" month="May" year="2026"/>
  </front>
</reference>

<reference anchor="OpenID4VCI" target="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html">
  <front>
    <title>OpenID for Verifiable Credential Issuance 1.0</title>
    <author initials="T." surname="Lodderstedt" fullname="Torsten Lodderstedt"/>
    <author initials="K." surname="Yasuda" fullname="Kristina Yasuda"/>
    <author initials="T." surname="Looker" fullname="Tobias Looker"/>
    <author initials="P." surname="Bastian" fullname="Paul Bastian"/>
    <date day="16" month="September" year="2025"/>
  </front>
</reference>

<reference anchor="OpenID.Federation.Wallet" target="https://openid.net/specs/openid-federation-wallet-1_0.html">
  <front>
    <title>OpenID Federation for Wallet Architectures 1.0 - draft 06</title>
    <author initials="G." surname="De Marco" fullname="Giuseppe De Marco"/>
    <author initials="R." surname="Hedberg" fullname="Roland Hedberg"/>
    <author initials="M.B." surname="Jones" fullname="Michael B. Jones"/>
    <author initials="J." surname="Bradley" fullname="John Bradley"/>
    <date day="12" month="November" year="2026"/>
  </front>
</reference>

<reference anchor="SAML2Meta" target="https://docs.oasis-open.org/security/saml/v2.0/saml-metadata-2.0-os.pdf">
  <front>
    <title>Metadata for the OASIS Security Assertion Markup Language (SAML) V2.0</title>
    <author initials="S." surname="Cantor" fullname="Scott Cantor"><organization>Internet2</organization></author>
    <author initials="J." surname="Moreh" fullname="Jahan Moreh"><organization>Sigaba</organization></author>
    <author initials="R." surname="Philpott" fullname="Rob Philpott"><organization>RSA Security</organization></author>
    <author initials="E." surname="Maler" fullname="Eve Maler"><organization>Sun Microsystems</organization></author>
    <date month="March" year="2005"/>
  </front>
  <seriesInfo name="OASIS Standard" value="saml-metadata-2.0-os"/>
</reference>

<reference anchor="REFEDS.SecurityContact" target="https://refeds.org/metadata/contactType/security">
  <front>
    <title>Security Contact Metadata Extension Schema</title>
    <author><organization>REFEDS</organization></author>
    <date day="25" month="April" year="2016"/>
  </front>
</reference>

<reference anchor="Sirtfi" target="https://refeds.org/wp-content/uploads/2022/08/Sirtfi-v2.pdf">
  <front>
    <title>A Security Incident Response Trust Framework for Federated Identity (Sirtfi) Version 2</title>
    <author><organization>REFEDS Sirtfi Working Group</organization></author>
    <date month="July" year="2022"/>
  </front>
</reference>

<reference anchor="RFC7493" target="https://www.rfc-editor.org/info/rfc7493">
  <front>
    <title>The I-JSON Message Format</title>
    <author initials="T." surname="Bray" fullname="T. Bray" role="editor"/>
    <date year="2015" month="March"/>
  </front>
  <seriesInfo name="RFC" value="7493"/>
</reference>

<reference anchor="RFC7519" target="https://www.rfc-editor.org/info/rfc7519">
  <front>
    <title>JSON Web Token (JWT)</title>
    <author initials="M." surname="Jones" fullname="M. Jones"/>
    <author initials="J." surname="Bradley" fullname="J. Bradley"/>
    <author initials="N." surname="Sakimura" fullname="N. Sakimura"/>
    <date year="2015" month="May"/>
  </front>
  <seriesInfo name="RFC" value="7519"/>
</reference>

<reference anchor="RFC8259" target="https://www.rfc-editor.org/info/rfc8259">
  <front>
    <title>The JavaScript Object Notation (JSON) Data Interchange Format</title>
    <author initials="T." surname="Bray" fullname="T. Bray" role="editor"/>
    <date year="2017" month="December"/>
  </front>
  <seriesInfo name="RFC" value="8259"/>
  <seriesInfo name="STD" value="90"/>
</reference>

<reference anchor="RFC2119" target="https://www.rfc-editor.org/info/rfc2119">
  <front>
    <title>Key words for use in RFCs to Indicate Requirement Levels</title>
    <author initials="S." surname="Bradner" fullname="S. Bradner"/>
    <date year="1997" month="March"/>
  </front>
  <seriesInfo name="BCP" value="14"/>
  <seriesInfo name="RFC" value="2119"/>
</reference>

<reference anchor="RFC8174" target="https://www.rfc-editor.org/info/rfc8174">
  <front>
    <title>Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words</title>
    <author initials="B." surname="Leiba" fullname="B. Leiba"/>
    <date year="2017" month="May"/>
  </front>
  <seriesInfo name="BCP" value="14"/>
  <seriesInfo name="RFC" value="8174"/>
</reference>

<reference anchor="RFC6901" target="https://www.rfc-editor.org/info/rfc6901">
  <front>
    <title>JavaScript Object Notation (JSON) Pointer</title>
    <author initials="P." surname="Bryan" fullname="P. Bryan" role="editor"/>
    <author initials="K." surname="Zyp" fullname="K. Zyp"/>
    <author initials="M." surname="Nottingham" fullname="M. Nottingham"/>
    <date year="2013" month="April"/>
  </front>
  <seriesInfo name="RFC" value="6901"/>
</reference>

<reference anchor="RFC6902" target="https://www.rfc-editor.org/info/rfc6902">
  <front>
    <title>JavaScript Object Notation (JSON) Patch</title>
    <author initials="P." surname="Bryan" fullname="P. Bryan" role="editor"/>
    <author initials="M." surname="Nottingham" fullname="M. Nottingham" role="editor"/>
    <date year="2013" month="April"/>
  </front>
  <seriesInfo name="RFC" value="6902"/>
</reference>

# Resolving a Leaf Entity's Metadata Using the object_member Operator {#chain-example}

This appendix is non-normative. The Trust Chain subject is the Leaf Credential
Issuer `https://university.example.edu`, a university that issues digital
degrees. It participates in a national research and education (R&E)
federation operated by the Intermediate Entity
`https://federation.example.org`, which is a Subordinate of the Trust Anchor
`https://ta.example.org`.

The Leaf's metadata is adapted from the non-normative examples in Appendices
A.1.1.2 and I.1 of [@OpenID4VCI]. The federation profile standardizes the
Credential Configuration identifier `UniversityDegreeCredential` for
university degrees, so Superiors can address that Credential Configuration by
name. The excerpts show the claims relevant to metadata resolution and omit
other parameters. Assume the Entity Statements have valid signatures, keys,
and timestamps, and the resolver supports `object_member`.

## Establish the Trust Chain {#chain-input}

The Leaf publishes its Entity Configuration with
`https://federation.example.org` as an authority hint and with the following
Credential Issuer metadata.

~~~ json
{
  "iss": "https://university.example.edu",
  "sub": "https://university.example.edu",
  "authority_hints": ["https://federation.example.org"],
  "metadata": {
    "openid_credential_issuer": {
      "credential_issuer": "https://university.example.edu",
      "credential_endpoint": "https://university.example.edu/credential",
      "credential_response_encryption": {
        "alg_values_supported": ["RSA-OAEP-256", "ECDH-ES"],
        "enc_values_supported": ["A128GCM"],
        "encryption_required": false
      },
      "credential_configurations_supported": {
        "UniversityDegreeCredential": {
          "format": "jwt_vc_json",
          "scope": "UniversityDegree",
          "cryptographic_binding_methods_supported": ["did:example"],
          "credential_signing_alg_values_supported": ["ES256"],
          "credential_definition": {
            "type": ["VerifiableCredential", "UniversityDegreeCredential"]
          },
          "proof_types_supported": {
            "jwt": {
              "proof_signing_alg_values_supported": ["ES256", "ES384", "EdDSA"]
            }
          }
        }
      }
    }
  }
}
~~~
Figure: Example Leaf Entity Configuration

The Intermediate Entity's Entity Configuration names `https://ta.example.org`
in `authority_hints`. The resolver obtains the Intermediate Entity's
Subordinate Statement about the Leaf and the Trust Anchor's Subordinate
Statement about the Intermediate Entity. The chain has four entries in the
order described by Section 4 of [@!OpenID.Federation].

1. The Leaf's Entity Configuration, issued by `https://university.example.edu`.
2. The Subordinate Statement issued by `https://federation.example.org` about
   `https://university.example.edu`.
3. The Subordinate Statement issued by `https://ta.example.org` about
   `https://federation.example.org`.
4. The Trust Anchor's Entity Configuration, issued by `https://ta.example.org`.

## Read the Two Subordinate Statements {#chain-statements}

The Trust Anchor's statement requires every Credential Issuer beneath the
Intermediate Entity to encrypt Credential Responses with one of three key
management algorithms. For Credential Issuers that offer the
`UniversityDegreeCredential` configuration, it also limits the algorithms
accepted for `jwt` key proofs. The policy contains no `essential` inside
`/UniversityDegreeCredential`, because such a rule would fail for Credential
Issuers that do not issue university degrees.

~~~ json
{
  "iss": "https://ta.example.org",
  "sub": "https://federation.example.org",
  "metadata_policy_crit": ["object_member"],
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_response_encryption": {
        "essential": true,
        "object_member": {
          "/encryption_required": {"value": true},
          "/alg_values_supported": {
            "subset_of": ["ECDH-ES", "ECDH-ES+A128KW", "ECDH-ES+A256KW"],
            "essential": true
          }
        }
      },
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential": {
            "object_member": {
              "/proof_types_supported": {
                "object_member": {
                  "/jwt/proof_signing_alg_values_supported": {
                    "subset_of": ["ES256", "ES384"]
                  }
                }
              }
            }
          }
        }
      }
    }
  }
}
~~~
Figure: Example Subordinate Statement from the Trust Anchor

The Intermediate Entity replaces the Leaf's outdated
`credential_response_encryption` value with the one registered when the Leaf
joined the federation. Its policy narrows the key proof algorithms to `ES256`
and supplies default display names for the Credential Configuration.

~~~ json
{
  "iss": "https://federation.example.org",
  "sub": "https://university.example.edu",
  "metadata": {
    "openid_credential_issuer": {
      "credential_response_encryption": {
        "alg_values_supported": ["ECDH-ES", "ECDH-ES+A256KW"],
        "enc_values_supported": ["A128GCM", "A256GCM"],
        "encryption_required": false
      }
    }
  },
  "metadata_policy_crit": ["object_member"],
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential": {
            "object_member": {
              "/proof_types_supported/jwt/proof_signing_alg_values_supported": {
                "subset_of": ["ES256"]
              },
              "/credential_metadata/display": {
                "default": [
                  {"name": "University Degree", "locale": "en-US"},
                  {"name": "Diploma Universitário", "locale": "pt-BR"}
                ]
              }
            }
          }
        }
      }
    }
  }
}
~~~
Figure: Example Subordinate Statement from the Intermediate Entity

## Resolve the Metadata Policy {#chain-merge}

The resolver collects `object_member` as a critical operator from both
statements. It then validates and processes the Trust Anchor's policy first,
followed by the Intermediate Entity's policy, as specified in Section 6.1.4.1
of [@!OpenID.Federation].

1. Normalize the Trust Anchor's policy. Its three nested pointers for
   `credential_configurations_supported` identify the token sequence
   `UniversityDegreeCredential`, `proof_types_supported`, `jwt`,
   `proof_signing_alg_values_supported`. Its rules for
   `credential_response_encryption` already use single-token paths.
2. Normalize the Intermediate Entity's policy. Its pointer
   `/proof_types_supported/jwt/proof_signing_alg_values_supported` inside
   `/UniversityDegreeCredential` identifies the same token sequence as the
   Trust Anchor's nested entries. Its default display names apply at
   `UniversityDegreeCredential`, `credential_metadata`, `display`.
3. At the shared path, intersect the two `subset_of` operands. The result is
   `["ES256"]`. The Trust Anchor's policy for `credential_response_encryption`
   and the Intermediate Entity's `default` occur in only one statement and are
   copied unchanged.

The resulting policy is shown below. Within
`credential_configurations_supported`, it uses one nested `object_member` at
`/UniversityDegreeCredential`, which is equivalent to the Absolute Paths
computed above.

~~~ json
{
  "metadata_policy": {
    "openid_credential_issuer": {
      "credential_response_encryption": {
        "essential": true,
        "object_member": {
          "/encryption_required": {"value": true},
          "/alg_values_supported": {
            "subset_of": ["ECDH-ES", "ECDH-ES+A128KW", "ECDH-ES+A256KW"],
            "essential": true
          }
        }
      },
      "credential_configurations_supported": {
        "object_member": {
          "/UniversityDegreeCredential": {
            "object_member": {
              "/proof_types_supported/jwt/proof_signing_alg_values_supported": {
                "subset_of": ["ES256"]
              },
              "/credential_metadata/display": {
                "default": [
                  {"name": "University Degree", "locale": "en-US"},
                  {"name": "Diploma Universitário", "locale": "pt-BR"}
                ]
              }
            }
          }
        }
      }
    }
  }
}
~~~
Figure: Example Resolved Policy for the Credential Issuer

## Apply the Immediate Superior's Metadata {#chain-override}

The resolver starts with the Leaf's `metadata` and applies the `metadata`
Claim from the Intermediate Entity's statement about the Leaf. Section 3.1.1
of [@!OpenID.Federation] gives that Claim whole-parameter precedence. It
replaces the Leaf's `credential_response_encryption` value with the object
supplied in the statement.

At this stage, the Credential Issuer metadata to which the resolved policy
will be applied is the following.

~~~ json
{
  "credential_issuer": "https://university.example.edu",
  "credential_endpoint": "https://university.example.edu/credential",
  "credential_response_encryption": {
    "alg_values_supported": ["ECDH-ES", "ECDH-ES+A256KW"],
    "enc_values_supported": ["A128GCM", "A256GCM"],
    "encryption_required": false
  },
  "credential_configurations_supported": {
    "UniversityDegreeCredential": {
      "format": "jwt_vc_json",
      "scope": "UniversityDegree",
      "cryptographic_binding_methods_supported": ["did:example"],
      "credential_signing_alg_values_supported": ["ES256"],
      "credential_definition": {
        "type": ["VerifiableCredential", "UniversityDegreeCredential"]
      },
      "proof_types_supported": {
        "jwt": {
          "proof_signing_alg_values_supported": ["ES256", "ES384", "EdDSA"]
        }
      }
    }
  }
}
~~~
Figure: Example Leaf Entity Metadata Before Policy Application {#fig-chain-input-metadata}

## Apply the Policy and Obtain Resolved Metadata {#chain-result}

### Evaluate Member Policies {#chain-result-evaluate}

The resolver reads the input metadata in (#fig-chain-input-metadata) and
evaluates the policies at paths with no descendant policy.

* In `credential_response_encryption`, `value` sets `encryption_required` to
  `true`. The `alg_values_supported` member is already a subset of the
  allowed algorithms, so it is unchanged and its `essential` check succeeds.
* In `credential_configurations_supported`, `subset_of` reduces the
  `proof_signing_alg_values_supported` member of the `jwt` proof type to
  `["ES256"]`. The `display` member under `credential_metadata` is absent, so
  the `default` supplies the two display names.

The resolver records these values for assembly.

### Assemble the Credential Configurations {#chain-result-assemble}

The resolver builds each parameter from its input value and the recorded
values. In `credential_configurations_supported`, it creates the
`credential_metadata` object to hold `display` and preserves the members that
have no policy. The assembled value is shown below.

~~~ json
{
  "UniversityDegreeCredential": {
    "format": "jwt_vc_json",
    "scope": "UniversityDegree",
    "cryptographic_binding_methods_supported": ["did:example"],
    "credential_signing_alg_values_supported": ["ES256"],
    "credential_definition": {
      "type": ["VerifiableCredential", "UniversityDegreeCredential"]
    },
    "proof_types_supported": {
      "jwt": {"proof_signing_alg_values_supported": ["ES256"]}
    },
    "credential_metadata": {
      "display": [
        {"name": "University Degree", "locale": "en-US"},
        {"name": "Diploma Universitário", "locale": "pt-BR"}
      ]
    }
  }
}
~~~
Figure: Example `credential_configurations_supported` After Assembly

### Check Required Members and Return the Metadata {#chain-result-check}

The resolved policy has no `essential` rule at an ancestor path. The
`essential` check on `credential_response_encryption` itself succeeds against
the assembled value. These checks establish that the assembled values can be
included in the Leaf's Resolved Metadata.

~~~ json
{
  "openid_credential_issuer": {
    "credential_issuer": "https://university.example.edu",
    "credential_endpoint": "https://university.example.edu/credential",
    "credential_response_encryption": {
      "alg_values_supported": ["ECDH-ES", "ECDH-ES+A256KW"],
      "enc_values_supported": ["A128GCM", "A256GCM"],
      "encryption_required": true
    },
    "credential_configurations_supported": {
      "UniversityDegreeCredential": {
        "format": "jwt_vc_json",
        "scope": "UniversityDegree",
        "cryptographic_binding_methods_supported": ["did:example"],
        "credential_signing_alg_values_supported": ["ES256"],
        "credential_definition": {
          "type": ["VerifiableCredential", "UniversityDegreeCredential"]
        },
        "proof_types_supported": {
          "jwt": {"proof_signing_alg_values_supported": ["ES256"]}
        },
        "credential_metadata": {
          "display": [
            {"name": "University Degree", "locale": "en-US"},
            {"name": "Diploma Universitário", "locale": "pt-BR"}
          ]
        }
      }
    }
  }
}
~~~
Figure: Example Resolved Metadata of the Leaf Entity

If the Intermediate Entity's statement omitted
`credential_response_encryption` from `metadata`, the policy would apply to
the Leaf's own value: `subset_of` would reduce `alg_values_supported` to
`["ECDH-ES"]`, and `value` would set `encryption_required` to `true`. If the
Leaf supported only `RSA-OAEP-256`, `subset_of` would produce an empty array.
The `essential` check accepts an empty array, but Section 12.2.4 of
[@OpenID4VCI] requires `alg_values_supported` to be a non-empty array, so the
Resolved Metadata would be invalid and could not be used, as described in
Section 6.1.4.2 of [@!OpenID.Federation]. Unlike `one_of`, two `subset_of`
operands with no common values do not cause a policy error when merged.

# Open Issues {#open-issues}

[[ To be removed from the final specification. ]]

1. Wildcard member selection. Pointers select members only by exact name, as
   described in (#paths). Should a future version define an operator, such as
   `each_member`, that applies a Member Policy to every member of the selected
   object? Such an operator would need rules for paths that select the same
   member both through a wildcard and by name, for example a generic rule from
   a Trust Anchor and a specific rule from an Intermediate Entity. One approach
   is to compute the intersections of overlapping patterns during resolution
   and to apply, to each member, the merged policy of the most specific
   matching pattern.
2. Array elements. Pointers cannot traverse arrays, so a policy cannot select
   an element of an array of objects, such as an entry of `display` selected
   by its `locale` in [@OpenID4VCI]. Is a mechanism to select array elements
   by the value of a member needed?

# Notices {#Notices}

Copyright (c) 2026 The OpenID Foundation.

The OpenID Foundation (OIDF) grants to any Contributor, developer, implementer,
or other interested party a non-exclusive, royalty free, worldwide copyright
license to reproduce, prepare derivative works from, distribute, perform and
display, this Implementers Draft, Final Specification, or Final Specification
Incorporating Errata Corrections solely for the purposes of (i) developing
specifications, and (ii) implementing Implementers Drafts, Final Specifications,
and Final Specification Incorporating Errata Corrections based on such
documents, provided that attribution be made to the OIDF as the source of the
material, but that such attribution does not indicate an endorsement by the
OIDF.

The technology described in this specification was made available from
contributions from various sources, including members of the OpenID Foundation
and others. Although the OpenID Foundation has taken steps to help ensure that
the technology is available for distribution, it takes no position regarding the
validity or scope of any intellectual property or other rights that might be
claimed to pertain to the implementation or use of the technology described in
this specification or the extent to which any license under such rights might or
might not be available; neither does it represent that it has made any
independent effort to identify any such rights. The OpenID Foundation and the
contributors to this specification make no (and hereby expressly disclaim any)
warranties (express, implied, or otherwise), including implied warranties of
merchantability, non-infringement, fitness for a particular purpose, or title,
related to this specification, and the entire risk as to implementing this
specification is assumed by the implementer. The OpenID Intellectual Property
Rights policy (found at openid.net) requires contributors to offer a patent
promise not to assert certain patent claims against other contributors and
against implementers. OpenID invites any interested party to bring to its
attention any copyrights, patents, patent applications, or other proprietary
rights that may cover technology that may be required to practice this
specification.

# Document History {#history}

[[ To be removed from the final specification ]]

-00

* Initial draft.

{numbered="false"}
# Acknowledgements {#Acknowledgements}

This specification builds on the metadata policy framework of OpenID
Federation.

[[ To be completed. ]]
