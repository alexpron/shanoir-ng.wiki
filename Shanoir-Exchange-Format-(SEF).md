The idea behind the Shanoir Exchange Format (SEF) is to simplify and standardise data exchange around Shanoir.
This means to standardise imports into Shanoir and exports from Shanoir, and exchanges of data between Shanoir
instances: Shanoir-old and Shanoir-NG.

As in the future we want to support BIDS exports and imports in Shanoir-NG, the basic idea is to base the SEF
on BIDS and extend what is necessary for Shanoir exchange. The handling of this format should be put into a
separate library to be used by ShanoirUploader and Shanoir servers in the future.

This page details the format.

# Subject
BIDS: participants.tsv (will list all patients and their relevant data, hash values etc.)
participants.tsv:
participant_id	sex	"birth date"	age	hashs... 
sub-0d2047861c37b5883cf6cb546ff2436808fbd708b63cb45b9c8b49ae62c7230b	M	25 23423...
(sub-xxx contains the subjectIdentifier)

All these infos go into that file coming from ShUp:
    <patientBirthDate>01/01/2011</patientBirthDate>
    <firstNameHash1></firstNameHash1>
    <firstNameHash2></firstNameHash2>
    <firstNameHash3></firstNameHash3>
    <lastNameHash1></lastNameHash1>
    <lastNameHash2></lastNameHash2>
    <lastNameHash3></lastNameHash3>
    <birthNameHash1></birthNameHash1>
    <birthNameHash2></birthNameHash2>
    <birthNameHash3></birthNameHash3>
    <birthDateHash></birthDateHash>