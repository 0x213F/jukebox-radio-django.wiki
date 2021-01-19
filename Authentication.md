# Motivation

This project was created using [Cookiecutter Django](https://github.com/pydanny/cookiecutter-django). As such, it came with a lot of free good stuff. Notably, [django-allauth](https://github.com/pennersr/django-allauth) was setup on the front-end and back-end. This authentication setup worked well for a short while.

Shortly after Jukebox genesis, the project got one repository larger ([jukebox-radio-react](https://github.com/0x213F/jukebox-radio-react)). As such, the front-end and back-end were separated onto different servers.

This completely devastated the existing authentication setup, as it was designed only to work when the front-end and back-end were being served from the same server.

Alas, thus has begun the journey of modifying the authentication system to fit the needs of the project.

# History

This section breaks down the history of the authentication system.

## Origin

As mentioned in the introductory _Motivation_ section, the initial Jukebox Radio authentication system was through [django-allauth](https://github.com/pennersr/django-allauth). The signup flow was as follows:

- Account creation via (email/ password).
- Verification email on account creation.
- User must verify email before accessing account.
- After verifying account via email, the user must login once more.
- Success! Logged in.

Notable features included:

- Account email management.
  - Ability to add and verify multiple email addresses to one account.
  - Ability to change primary email address on the account.
- Password reset (via email).
- Login attempt limit/ timeout

## Origin (departure)

With React, the decision was made to pivot to using JWT authentication.

## JWT

There are a lot of choices on the market for Django JWT authentication. After some research, [SimpleJWT](https://github.com/SimpleJWT/django-rest-framework-simplejwt) was chosen because it seemed like the most actively supported package.

## JWT (alternatives)

At the time of writing this (19/01/2021), there is a need to expand the capabilities of the authentication system. At a bare minimum, there should be some sort of email stuff happening in the backend that way the user can verify their email and trigger a password reset. Before a public launch, there should also be a login attempt limit and timeout.

## Brainstorming

At this point, it probably seems obvious that [django-allauth](https://github.com/pennersr/django-allauth) should be the solution.

- A quick web search for "using allauth with react" yields no good results. There are some discussions on GitHub which all lead to dead-ends.
- Searching for "django allauth jwt tutorial" at best yields [this advice](https://stackoverflow.com/questions/26851466/generate-jwt-when-signing-in-with-allauth#answer-51125326).

