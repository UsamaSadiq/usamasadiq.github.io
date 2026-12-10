---
layout: page
title: Evidence
icon: fas fa-magnifying-glass
order: 4
permalink: /evidence/
---

Every claim on this site should be checkable. These are the public records behind it: live GitHub searches, the files that name me as a maintainer, and the issues where the work happened. The searches update themselves, so they will drift above the rounded figures quoted elsewhere on the site.

## Pull requests

- [Merged pull requests I authored in Open edX](https://github.com/search?q=is%3Apr%20author%3AUsamaSadiq%20is%3Amerged%20org%3Aopenedx%20org%3Aopenedx-unsupported&type=pullrequests): the `openedx` organization plus `openedx-unsupported`, where Open edX moves retired repositories. This is the source of the "800+ merged pull requests across 140+ Open edX repositories" figure.
- [Pull requests from other contributors I reviewed](https://github.com/search?q=is%3Apr%20reviewed-by%3AUsamaSadiq%20org%3Aopenedx%20org%3Aopenedx-unsupported%20-author%3AUsamaSadiq%20-author%3Aedx-requirements-bot%20-author%3Aapp%2Fdependabot%20-author%3Aapp%2Frenovate%20-author%3Aapp%2Fgithub-actions%20-author%3Aedx-cache-uploader-bot&type=pullrequests): the same two organizations, with my own pull requests and the automated dependency-upgrade bots filtered out. This is the source of the "1,600+ reviewed" figure.
- [All pull requests I reviewed, bots included](https://github.com/search?q=is%3Apr%20reviewed-by%3AUsamaSadiq%20org%3Aopenedx%20org%3Aopenedx-unsupported&type=pullrequests): most of the difference is routine dependency-upgrade pull requests.
- [Merged pull requests in the legacy edX organization](https://github.com/search?q=is%3Apr%20author%3AUsamaSadiq%20is%3Amerged%20org%3Aedx&type=pullrequests), from before the code moved to `openedx`.

## Packages I maintain

I am the named owner in the `catalog-info.yaml` of five Open edX repositories. Each link opens that file:

- [django-config-models](https://github.com/openedx/django-config-models/blob/master/catalog-info.yaml)
- [django-user-tasks](https://github.com/openedx/django-user-tasks/blob/master/catalog-info.yaml)
- [edx-rest-api-client](https://github.com/openedx/edx-rest-api-client/blob/master/catalog-info.yaml)
- [pytest-repo-health](https://github.com/openedx/pytest-repo-health/blob/master/catalog-info.yaml)
- [edx-repo-health](https://github.com/openedx/edx-repo-health/blob/master/catalog-info.yaml)

Release, Python-version and download badges for each are on the [Maintaining]({{ '/maintaining/' | relative_url }}) page.

## Core Contributor

- [Nomination thread on the Open edX forum](https://discuss.openedx.org/t/14562) (December 2024). Access was granted in January 2025.

## Selected records

- [certifi, uv and pip upgrade across Open edX](https://github.com/openedx/public-engineering/issues/574): the tracking issue for the October 2026 eMudhra CA key-compromise response, and [the Verawood release fix](https://github.com/openedx/openedx-platform/pull/39280).
- [OSSvitals proposed as Open edX's maintenance-tracking tool](https://github.com/openedx/public-engineering/issues/576): the deprecation proposal to replace Backstage with OSSvitals. Proposed, not yet accepted.
- [OSSvitals source code](https://github.com/UsamaSadiq/OSSvitals) and [the live Open edX dashboard](https://openedx.ossvitals.org).

## Upstream, outside Open edX

Issues and pull requests I file in other open-source projects are tracked on a [public GitHub project board](https://github.com/users/UsamaSadiq/projects/1), open ones included. The merged ones are listed on the [Maintaining]({{ '/maintaining/' | relative_url }}) page.

## Talks and press

- [Open edX Conference 2024 recording](https://www.youtube.com/watch?v=kbt5n8Erv-s), co-presented with Muhammad Soban Javed. More on the [Talks]({{ '/talks/' | relative_url }}) page.
- [The News on Sunday interview](https://www.thenews.com.pk/tns/detail/1341593-talent-often-hides-behind-circumstance), September 2025. More on the [Press]({{ '/press/' | relative_url }}) page.
