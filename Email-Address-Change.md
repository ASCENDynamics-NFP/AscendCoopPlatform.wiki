## Email Address Change

### Overview

For security reasons, when a user changes their email address, an email is sent to their original address to confirm and review the change.

### Template Details

- **Sender Name:** ASCENDynamics NFP
- **From:** noreply@ascendcoopplatform-dev.firebaseapp.com
- **Reply To:** support@ascendynamics.org
- **Subject:** Your sign-in email was changed for %APP_NAME%

### Message Body

**Message:**
```
Hello %DISPLAY_NAME%,

Your sign-in email for %APP_NAME% was changed to %NEW_EMAIL%.

If you didn’t ask to change your email, follow this link to reset your sign-in email.

[Reset Sign-in Email](https://ascendcoopplatform-dev.firebaseapp.com/__/auth/action?mode=action&oobCode=code)

Thanks,

Your %APP_NAME% team
```