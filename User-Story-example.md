Once authenticated, managers and developers should be able to edit some information about their profile. Some of the information is only displayed and not editable.

## Not editable information
- **Last name**: required, alpha, length [1, 255].
- **First name**: required, alpha, length [1, 255].
- **Internal identifier**: required, pattern = Firstname first letter + Lastname max 6 first letters + hiring date `ddmmyy`.
- **Internal email**: required, standard email address format. 
- **Position**: required, alpha, length [1, 50]. One of "Manager", "Developer".
- **Contract type**: required, alpha, length [1, 50]. One of "Apprenticeship", "Fixed-term" or "Permanent"
- **Hiring date**: required, the formatted date (Month abbreviation, Day with leading zeros, Year)

## Form labels and constraints
- **Image**: optional, upload. Help text: "Photo, avatar or any image."
- **Description**: optional, alphanum, length [1, 1000]. Help text : "Text with a maximum of 1000 chars."
- **Button**: "Update profile"

**Examples:**
- **Last name**: MARSHALL
- **First name**: Frank
- **Internal identifier**: FMARSHA010406
- **Internal email**: first.last@domain.com
- **Poisition**:  Developer
- **Contract type**:  Permanent
- **Hiring date**: Feb 02, 1998
- **Image**: display of the image if any, a fake one if none
- **Description**: I am the best manager in the world!

## Acceptance criteria
**GIVEN** compliant inputs
- **WHEN** I submit the form **THEN** the profile is updated, the form is reseted, the page is refreshed with new image and description (optional) and I get a success message "Profile updated with success."

Story points : **20**