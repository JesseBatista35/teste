Windows PowerShell
Copyright (C) Microsoft Corporation. All rights reserved.

PS C:\Users\p585600> Get-ADUser s736651 -Properties LockedOut, PasswordExpired, PasswordLastSet, Enabled, AccountExpirationDate |
>>   Select Name, Enabled, LockedOut, PasswordExpired, PasswordLastSet, AccountExpirationDate
Get-ADUser : O termo 'Get-ADUser' não é reconhecido como nome de cmdlet, função, arquivo de script ou programa
operável. Verifique a grafia do nome ou, se um caminho tiver sido incluído, veja se o caminho está correto e tente
novamente.
No linha:1 caractere:1
+ Get-ADUser s736651 -Properties LockedOut, PasswordExpired, PasswordLa ...
+ ~~~~~~~~~~
    + CategoryInfo          : ObjectNotFound: (Get-ADUser:String) [], CommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\p585600>

