# Document processing

A maintenance coordinator wants consistent spreadsheet rows from recurring service forms. The workflow reads a documented template in a text PDF or plain-text file and preserves the source locations for review.

1. Inspect the completed PDF record. The form says `Hours: 2.5` on page 1, text line 7. The report displays the normalized value **2.50**.
2. Verify the completed record and the scheduled plain-text record. The approved export carries per-field source references and fingerprints for both files.
3. Leave the third record out of the export. It has a missing customer, a completion date before the service date, and conflicting hours.

The verified workflow covers the documented templates with selectable text. It does not perform OCR on scans.

[Open full-size review](../media/document-processing.png) · [Download approved records CSV](../evidence/document-processing.csv)

![Three service records with approval on two and exceptions on the third](../media/document-processing.png)
