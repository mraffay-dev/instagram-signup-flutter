# Instagram Sign-Up Flutter Project

A beginner-friendly Flutter assignment project that recreates an Instagram-inspired sign-up screen.

## Features
- Full Name and Username validation (required, minimum 3 characters)
- Email validation
- Password validation (minimum 8 characters)
- Confirm Password matching
- Simulated duplicate email checking
- Success AlertDialog
- Password visibility toggles
- Responsive, scrollable layout

## Run in VS Code
1. Extract this ZIP file.
2. Open the `instagram_signup_flutter` folder in VS Code.
3. Open the terminal in VS Code.
4. Run:
   ```bash
   flutter pub get
   flutter run
   ```

## Test cases
- Leave fields empty and tap **Create Account** to see validation errors.
- Enter `test@gmail.com` with otherwise valid details to see **User already exists**.
- Enter a different valid email, such as `raffay@example.com`, and use a password of at least 8 characters to see the success dialog.

## Important
This assignment uses a hardcoded list to simulate a database. It does not create a real account or store user information.
