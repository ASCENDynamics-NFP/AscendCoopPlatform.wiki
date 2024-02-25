## Email Address Verification

### Overview

When a user signs up using an email address and password, you can send them a confirmation email to verify their registered email address.

### Template Details

- **Sender Name:** ASCENDynamics NFP
- **From:** noreply@ascendcoopplatform-dev.firebaseapp.com
- **Reply To:** support@ascendynamics.org
- **Subject:** Welcome to %APP_NAME% - Please Verify Your Email

### Message Body

**Message:**
```
Hello %DISPLAY_NAME%,

Follow this link to verify your email address.

[Verify Email Address](https://ascendcoopplatform-dev.firebaseapp.com/__/auth/action?mode=action&oobCode=code)

If you didn’t ask to verify this address, you can ignore this email.

Thanks,

Your %APP_NAME% team
```