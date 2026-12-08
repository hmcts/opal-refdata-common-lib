# opal-opal-refdata-common-lib

Prompt:
objects/*.json from reusable object definitions in $defs
•
records/*.json from record definitions in $defs
Preserve each excerpt exa“Using the attached schema.json, generate matching excerpt files following the existing SCHEMA_WORK/V3.0 structure and naming conventions. Create:
•
header/header.json from properties.header
•
ctly, including all properties, required fields, constraints, $refs, allOf, and additionalProperties. After generating them, verify every excerpt matches its source section in schema.json and report any issues.”


please carefully explode the 3.6 schema file into its sub-directory following existing pattern.
All excerpt created must be perfect extract from main schema file with no edits.


Please compare schemas 3.3 and 3.6, reporting in a table per dataset

3.3. -> 3.6

The comparison below uses the dataset and shared-object JSON files in V3.3 and V3.6. Formatting and validation-rule ordering changes are omitted.
Dataset
Changes from 3.3 to 3.6
Offence
Adds optional, nullable offence_type, a string with a maximum length of 2.
Result
result_parameters[].hint maximum length decreases from 500 to 200. A CheckNextPermittedActionsType rule is added, but its empty {} alternative makes it always pass, so it imposes no validation restriction.
Prosecutor
No changes in the dataset record or its shared objects.
Court
The shared contact-information email pattern permits additional special characters in the local part, but rejects leading, trailing or consecutive dots there.
LJA
For lja_type = CRWCRT, lja_location_code must now start with C rather than any uppercase letter. Codes 02 and 48 are removed from the permitted two-digit segment; 62 and 63 are added.
Prison
The custom uniqueness key on name is renamed from PrisonsUniqueKey to CSDSOrganisationUniqueKey.
Enforcer
enforcer_code gains exclusiveMinimum: 0, so numeric values must be positive.
Central Authority
No changes in the dataset record or its shared objects.
Major Creditor
Required short_name is replaced by required MajorCreditorCode (maximum 4 characters). The custom uniqueness key changes to the combination of MajorCreditorCode and business_unit. The business_unit enum changes from 1234 and 5678 to a list of 54 values. bank_account_number must now be exactly 10 digits. A new sort-code rule requires at least six characters and disallows letters; its existing maximum length still applies.
Court Fee
No changes in the dataset record or its shared objects.
The message header is unchanged. The Major Creditor sort-code rule uses not with properties and no required, so under standard JSON Schema semantics it also rejects an omitted sort_code.

LJA - just expectedlja_location_code validation change
Prison - key name change. REPORT
Prosecutors - no change
Results -
1. result_parameters[].hint maximum length decreases from 500 to 200. FINE!
2. A CheckNextPermittedActionsType rule is added, BUT HAS NO EFFECT ON VALIDATION. REPORT>
but its empty {} alternative makes it always pass, so it imposes 

Court Fee - no change

Enforcer
    enforcer_code gains exclusiveMinimum: 0, so numeric values must be positive. FINE

---------------

Offence
    Adds optional, nullable offence_type, a string with a maximum length of 2. FINE

Major Creditor -
    Required short_name is replaced by required MajorCreditorCode (maximum 4 characters). FINE 
    The custom uniqueness key changes to the combination of MajorCreditorCode and business_unit. FINE
    The business_unit enum changes from 1234 and 5678 to a list of 54 values. FINE
    bank_account_number must now be exactly 10 digits. FINE
    A new sort-code rule requires at least six characters and disallows letters; its existing maximum length still applies. FINE




