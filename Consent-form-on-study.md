This specification is linked to the ideas on:
https://open-brain-consent.readthedocs.io/en/stable/index.html

Each study responsible in Shanoir-NG should be able to configure and upload a consent form
to his study in Shanoir, using the web interface of sh-ng. Then the study members has to upload the signed study-specific consent form has a .pdf file, using the web interface of sh-ng as well.

On the page Study Edit - Details on study, all users that can administrate a study, are able to
upload a .pdf file to this study containing the consent form. Technically the same mechanisms
as for the study protocol file will be used, as a base. A new area should be introduced for this:
between General and Default access level, called Consent form.

Each time a study administrator uploads a new version of this pdf, the file is versioned by default,
starting with version 1, then version 2, version 3 etc.

Each time an user connects with his account to Shanoir, and is member of a study, where a new
version of the consent form is available, he will have to accept the consent form before accessing
to the study. The acceptance of each version of the consent form by the user is stored in the
database, or his refusal. The next time he connects, if refused, he will be asked again to accept.
This will happen up to 3 times, if refused 3 times, he will not be asked again after. No admin will
have the right to change this flag for the user, as he himself has to accept the consent form.

This introduces a new level of security into sh-ng, that data access will have to be linked with an
acceptance of the latest version of the consent form, next to him being member of the study and
having the proper rights, see the rights management in Shanoir-NG : https://github.com/fli-iam/shanoir-ng/wiki/Roles-and-rights-specification .