## Summary

[OpenID Connect](https://openid.net/connect/) can be integrated to Agate in three different ways:

1. Agate is an OpenID Connect provider: this is already partly the case, but the implementation needs to be completed (discovery URL, JSON web key set),
2. An external OpenID Connect provider can be used to prefill the sign-up form: the claims extracted from the user info object retrieved from the provider can be used to preset the values of the signup fields,
3. An external OpenID Connect provider can be used to delegate authentication: identity is verified by redirecting the user to the provider and finally start an OBiBa session in Agate, with an associated user profile.

## Rational

Integrate with institution's existing ID providers which most likely support OpenID Connect. 

## User Stories

*Describe simply who is doing what and how to obtain the result.*

| #   | Who           | What          | How           | Result        |
| --- | ------------- | ------------- | ------------- | ------------- |
| 1   |               |               |               |               |
| 2   |               |               |               |               |
| ... |               |               |               |               |

## Scope

Implementing these features will affect:

* Agate: sign in/sign up web services and pages,
* Mica: sign in page,
* Drupal/Agate module: sign in and sign up pages. 

## Design and Implementation Plan

### OBiBa Commons

There are number of base functionalities (domain, OpenID Connect processing and servlet filters) that are already available in [obiba-oidc](https://github.com/obiba/obiba-commons/tree/master/obiba-oidc). See usage of this library in Opal.

### Sign in with ...

The purpose of this feature is to enable authentication delegation to an OpenID Connect provider. Just like with the other authentication delegates, the user profile MUST exist in Agate (delegated authentication success is not enough). See **Sign up with ...** section.

#### Diagrams

[Sign in swim lanes](https://drive.google.com/file/d/1zG43U1WZefoQR4odnSgm0QhPRPh53aBl/view?usp=sharing)

#### Domain

#### Web Services

#### UI Mockups

### Sign up with ...

The purpose of this feature is to use OpenID Connect User Info object to prepare the user sign up: the Agate user profile form will be prefilled (most probably there will be missing Agate specific user attributes, thus the form is still to be displayed (or is it a configuration option?)).

#### Diagrams

[Sign up swim lanes](https://drive.google.com/file/d/16tVa9p01IeWQT1lv5eQs0FE7zrOxixWz/view?usp=sharing)

#### Domain

#### Web Services

#### UI Mockups

### Agate OpenID Connect API

Complete API by implementing [metadata discovery](https://openid.net/specs/openid-connect-discovery-1_0.html#ProviderMetadata) (simplifies the client configuration) and [JSON web keys](https://auth0.com/docs/jwks) (enable JWT object signature verification) web services.

## Test/Demo Plan

The testing will be done with:

* [Keycloak](https://www.keycloak.org/)
* [gluu](https://www.gluu.org/) ?
* [ORCID sandbox](https://sandbox.orcid.org/), see [Getting started with your ORCID integration](https://members.orcid.org/api/getting-started) and the [ORCID OpenID Connect API documentation](https://github.com/ORCID/ORCID-Source/blob/master/orcid-web/ORCID_AUTH_WITH_OPENID_CONNECT.md),
* [GitHub](https://github.com) (as some data harmonization work happens on GitHub).

It should also be possible for Opal to connect to Agate as an external OpenID Connect provider. This would allow to test the OpenID Connect API of Agate.

## Unresolved Issues

### OAuth in R

It would be nice to support OAuth access in the R API of OBiBa tools, to avoid username/password usage. This is also an OAuth use case: authorizing application (Opal, Agate, Mica) resources access on behalf of a user to an application (the R script).