# DICOM Anonymizer

The DICOM anonymizer script can be run from the command line to anonymize all files in a folder. The script assumes every file in the folder belongs to the same patient. By default, the PatientName attribute of all files will be changed to "Anonymous" but a custom name can be provided with the "-n" option.

Currently, the following DICOM fields are mangled:
RTPlanTime, ReviewTime, StudyTime, RTPlanDate, ReviewDate, StudyDate,
PatientBirthDate, PatientName, PatientID, StudyID, ReviewerName.

UIDs are kept unchanged, and all files in the folder will be assigned the same (randomly generated) PatientID and StudyID.

# Example
`python anonymize_dicom.py /home/marc/ent_folder -n ENT_PATIENT`
