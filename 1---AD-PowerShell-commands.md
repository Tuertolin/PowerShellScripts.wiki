# Add an AD user to a group


`Add-ADGroupMember -Identity SvcAccPSOGroup -Members SQL01,SQL02`

`Get-ADPrincipalGroupMembership username | select name`

name
----
Domain Users
Domain Computers
Workstation Admins
Company Users
Company Developers
AutomatedProcessingTeam

Get AD-User like:

$myVar = '*test*'
`Get-ADUser -Filter {name -like $mvVar} -Properties name | Select-Object Name`
