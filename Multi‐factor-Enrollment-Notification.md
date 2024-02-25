## Multi-factor Enrollment Notification

### Overview

This email is sent to users when they add multi-factor authentication to their account. It notifies them about the addition of the second-factor authentication method and provides a link to remove it if the action was not initiated by the user.

### Template Details

- **Sender Name:** ASCENDynamics NFP
- **From:** noreply@ascendcoopplatform-dev.firebaseapp.com
- **Reply To:** support@ascendynamics.org
- **Subject:** You've added 2-step verification to your %APP_NAME% account.

### Message Body

**Message:**
```
Hello %DISPLAY_NAME%,

Your account in %APP_NAME% has been updated with %SECOND_FACTOR% for 2-step verification.

If you didn't add this 2-step verification, click the link below to remove it.

[Remove 2-Step Verification](https://ascendcoopplatform-dev.firebaseapp.com/__/auth/action?mode=action&oobCode=code)

Thanks,

Your %APP_NAME% team
```