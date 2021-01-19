# 1) Study administration: enable and configure consent form (charte)
Each study responsible in Shanoir-NG should be able to configure and upload a consent form (charte)
to his study in Shanoir, using the web interface of sh-ng. Example: new study creation with the name
_studyWithConsentForm_.

On the page Study Edit - Details on study, all users that can administrate a study, are able to
upload a .pdf file to this study containing the consent form. Technically the same mechanisms
as for the study protocol file will be used, as a base. A new area should be introduced for this:
between General and Default access level, called Consent form.

Consent form (charte) type:
- Simple PDF file
- Dev version 1.0: the consent form can be managed as the study protocol file and can be deleted too or replaced by the
study responsible
- Dev version 2.0: each time a study administrator uploads a new version of this pdf, the file is versioned by default,
starting with version 1, then version 2, version 3 etc.

An user can upload a .pdf file to a study (see protocol file today) and the pdf contains the "charte“.
As it could be important to prove what the pdf contained, we should not propose a solution with a
web link. All outside web resources can change at any time, so we should have a real copy of the entire „charte“ on our hard disk.

# 2) User login, new member to study _studyWithConsentForm_, display consent form (charte)
Version 1) For each study with a consent form the user will have to accept (checkbox) the consent form.
Version 2) Then the study member has to upload the
signed study-specific consent form (e.g. as a .pdf file), using the web interface of sh-ng as well.
In a first version this will only work for newly created studies

Each time an user connects with his account to Shanoir, and is member of a study, where a new
version of the consent form is available, he will have to accept the consent form before accessing
to the study. The acceptance of each version of the consent form by the user is stored in the
database, or his refusal. The next time he connects, if refused, he will be asked again to accept.
This will happen up to 3 times, if refused 3 times, he will not be asked again after. No admin will
have the right to change this flag for the user, as he himself has to accept the consent form.

This introduces a new level of security into sh-ng, that data access will have to be linked with an
acceptance of the latest version of the consent form, next to him being member of the study and
having the proper rights, see the rights management in Shanoir-NG : https://github.com/fli-iam/shanoir-ng/wiki/Roles-and-rights-specification.

**Work for existing and newly created studies**

This specification is linked to the ideas on:
https://open-brain-consent.readthedocs.io/en/stable/index.html

# Implementation proposal
## MS Studies
User is added as member to study with consent form:
1. store its user_rights in ms_studies database
2. send an event to MS users, that a consent form will have to be displayed
This event includes the StudyUserCommand, with the rights given

## MS Users
1. Check for open consent form requests to display to the user after login
2. Manage consent form acceptance for versions
3. broadcast StudyUserCommand for datasets and import, when accepted

