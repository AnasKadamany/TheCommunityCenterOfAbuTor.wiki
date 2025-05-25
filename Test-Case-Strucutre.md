<html>
<body>
<!--StartFragment--><html><head></head><body>
Test ID | Test Scenario | Pre-Conditions | Test Steps | Test Data | Expected Result
-- | -- | -- | -- | -- | --
TC001 | Create Event | Admin logged in | Fill all fields in "Add Event" modal, submit | Title, description, image, date | Event is created and appears on dashboard
TC002 | Edit Event | Event exists | Open event modal, edit fields, save | New title, new time | Updated event visible
TC003 | Delete Event | Event exists | Click delete, confirm | Event ID | Event no longer in list
TC004 | Register for Event | Public user | Fill and submit register form | Name, phone, event ID | Success message shown, entry in DB
TC005 | Submit Complaint | Public user | Fill and submit complaint modal | Name, phone, description | Confirmation message, data saved
TC006 | Load Events in Arabic | Site in Arabic | Switch language to Arabic | Lang = ar | Events appear in Arabic
TC007 | View Upcoming Events | At least 3 future events exist | Load homepage | – | Only 3 nearest future events shown
TC008 | Create News | Admin logged in | Fill news form, submit | Title, description, image | News appears on dashboard
TC009 | Edit News | News exists | Click edit, change content, save | New title, date | Updated news visible
TC010 | Delete Registration | Registration exists | Admin deletes registration | Registration ID | Row removed, DB updated

</body></html><!--EndFragment-->
</body>
</html>