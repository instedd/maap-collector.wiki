# Lab Record Imports

When uploading Lab Record Imports to the server, you may want to specify which columns
contains Patient ID values or Patient Health Information. This data is extremely 
sensitive and has to be treated specially, so it remains protected.
Maap Collector offers that capability through an Import Wizard.

At this moment, Import Wizard is enabled only whenever the `Site` you're working on
has a `Hospital`. If you're working on a `Site` that doesn't have a `Hospital` you can
skip `Patient Identification` section.

## Patient Identification (PID)

In the first step of the wizard you can specify if one of the columns of your file
contains PID values. When you mark one of your columns as `Patient Id`, 
you are telling the server to hash the values of that columns, 
in order to keep the patient's anonymity.

If your file contains a `Patient ID` column, but it is already hashed (e.g if your file
has already been processed by `WHONET` tool, you don't have to hashed them again.

## Patient Health Information (PHI)