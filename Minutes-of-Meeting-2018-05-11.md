# Minutes of Meeting 2018-05-11

Meeting started at: 17:00 CEST
Meeting ended at: 17:30 CEST

# Attendees

* Kumar Akshay
* Maik Derstappen
* Alexander Loechel
* Encolpe Degoute

# Topics

## Project outline

Maik and Akshay have worked on the project outline (https://github.com/orgs/plone/projects/2) and we all agree that this is the minimal project deliverable:

* https://github.com/plone/bobtemplates.plone/issues/274
* https://github.com/plone/bobtemplates.plone/issues/270
* https://github.com/plone/bobtemplates.plone/issues/212
* https://github.com/plone/bobtemplates.plone/issues/275
* https://github.com/plone/plonecli/issues/21
* https://github.com/plone/plonecli/issues/23
* https://github.com/plone/plonecli/issues/22
* https://github.com/plone/bobtemplates.plone/issues/45
* https://github.com/plone/bobtemplates.plone/issues/281
* https://github.com/plone/bobtemplates.plone/issues/280
* https://github.com/plone/bobtemplates.plone/issues/130
* https://github.com/plone/bobtemplates.plone/issues/282
* https://github.com/plone/bobtemplates.plone/issues/44
* https://github.com/plone/bobtemplates.plone/issues/285

All tickets should be solved by separate feature-branch pull requests.
@encope and @loechel will review and give input.
@MrTango will have the final word on approve and merge as he is the Stakeholder for both packages

## First Pull request

https://github.com/plone/bobtemplates.plone/pull/284

Discussion about the background of this task, template and process. Maik did explain those backgrounds.

For all pushes to github please run tests for linting and packages test locally first:

    $ tox -e lint-py27,py27-packagetests

# Organisational

Next Meeting is Wednesday 16.05.2018 15:00 UTC --> 17:00 CEST --> 20:30 IST