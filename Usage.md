# Import Wizard

Maap Collector tool offers hashing and obfuscation capabilities through and Import Wizard,
to avoid exposing sensitive data in the server.

Regarding Lab Records, at this moment Import Wizard is enabled only whenever the `Site` 
you are working on has a `Hospital`. If your Site does not have a `Hospital`, it is likely
that you will not have any patient related information you would like to mark as confidential.
Therefore, the Wizard was removed in order to make import process more straightforward.

Import Wizard for Electronic Pharmacy Stock Records is enabled for every type of `Site`.

## Patient Health Information (PHI)

When uploading Lab Record Imports to the server, you may want to specify which columns contains
sensitive data. 

In the first step of the wizard you can specify which of your columns
contains sensitive data and mark them as `PHI`. Values 
of those columns will be obfuscated in the file stored server side. 

## Lab Record Imports: Patient Identification (PID)

When uploading Lab Record Imports to the server, you may want to specify which columns
contains Patient ID values or Patient Health Information. This data is extremely 
sensitive and has to be treated specially, so it remains protected.
Maap Collector offers that capability through an Import Wizard.

At this moment, Import Wizard is enabled only whenever the `Site` you're working on
has a `Hospital`. If you're working on a `Site` that doesn't have a `Hospital` you can
skip `Patient Identification` section.

### Patient Identification (PID)

In the first step of the wizard you can specify if one your columns
contains PID values. When you mark one of your columns as `Patient Id`, 
you are telling the server to hash the values of that columns, 
in order to keep the patient's anonymity.

If your file contains a `Patient ID` column, but it is already hashed (e.g if your file
has already been processed by `WHONET` tool), you don't have to hashed them again.