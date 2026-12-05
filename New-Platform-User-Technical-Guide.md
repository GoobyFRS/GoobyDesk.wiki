# New Employee Login Provisioning

When creating an employee with login access enabled, GoobyDesk writes two records:

1. The HR profile goes into `HrStore`.
2. The auth record goes into `EmployeeStore`.
3. The profile page shows the temporary password once.

## Flow

`new_employee()` reads the form, builds the HR record with `_build_employee_record()`, then calls `_provision_employee_login_access()` when login access is enabled.

That helper uses:

- `_derive_auth_username()` to pick a unique username.
- `_map_hr_role_to_auth_payload()` to convert the HR role into login roles.
- `_build_employee_auth_record()` to build the auth payload.

If provisioning fails after the HR record is saved, the handler attempts to remove that HR record. The two files are not updated transactionally: a failure after the auth save can leave an auth record behind.

## Variables

- `employee_id`: the default login username.
- `auth_username_override`: optional username from the form.
- `create_login_access`: checkbox value that turns provisioning on or off.
- `temporary_password`: one-time password shown after creation.
- `provisioning_status`: HR access state, such as `pending`, `complete`, or `disabled`.
- `login_enabled`: flag stored in the HR access block.

## Functions

- `new_employee()`: handles the create request.
- `_build_employee_record()`: builds the HR employee object.
- `_build_employee_access()`: builds the HR access block.
- `_provision_employee_login_access()`: creates the auth record and password.
- `_build_employee_auth_record()`: stores auth fields like `tech_username`, `roles`, and `password_hash`.

## Notes

- The auth username must be 3-32 characters.
- Allowed characters are letters, digits, `_`, and `-`.
- The login page accepts the new auth record using `tech_username`.
- The generated password is shown once, but is not configured to expire and the application does not enforce a password change. Share it securely.
- The provisioning password is flashed through Flask's session. Flask's default session cookie is signed, not encrypted; do not treat it as confidential storage.
- Editing the HR profile does not synchronize changes to the separate auth record. Deleting the HR profile attempts to remove the matching auth record.
- The password-reset route requires `admin` in its decorator, but managers also pass because of the global bypass. It updates the auth record and displays the generated password once.
