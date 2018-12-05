# User Profile

### Profile
A user who is signed in may click on the "Profile" button on the top right of the page to view information such as their name and address in the user information section, change email in the change email section and change password in the change password section.

### Change Address (Implemented by Joy)
A user can click on the user information section and in the full address text input, it shows their current address that we have stored in our database. They can update their address by typing in a new address and click on  "update address" button to update their address to the new address.

### Change Email (Implemented by Gerry)
A user can click on the change email section where they can change their email address. In order for the user to change their email address, they must enter in their current password that they used to login and their new email address that they would like to change to. They can then click on "change email" button and checks if the user enters the correct current password, if the current password is incorrect, it throws an error and prompt the user to re-enter their current password and new email address.

### Change Password (Implemented by Gerry)
A user can click on the change password section where they can change their password. In order for the user to change their password, they must enter in their current password that they used to login and their new password that they would like to change to. They can then click on "change password" button and checks if the user enters the correct current password, if the current password is incorrect, it throws an error and prompt the user to re-enter their current password and new password.
<br>
<br>
### Fixed Bugs:
- Fixed an issue where the current password and the new password has the same id label (Fixed by Gerry)
- Fixed mirror text issue that "Address update successfully!" message shows up when user successfully change address instead of "Email update successfully!" (Fixed by Joy)
- Validate address before user can successfully change it for an account. (Fixed by Joy)
- Fixed firebase import from firebase library, not from Config file. (Fixed by Seng)