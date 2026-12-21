Get-ADUser s736651 -Properties LockedOut, PasswordExpired, PasswordLastSet, Enabled, AccountExpirationDate |
  Select Name, Enabled, LockedOut, PasswordExpired, PasswordLastSet, AccountExpirationDate
