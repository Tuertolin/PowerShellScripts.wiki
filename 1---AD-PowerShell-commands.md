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

Move ADUser to another Organization Unit

`Move-ADObject -Identity "OU=ManagedGroups,DC=Fabrikam,DC=Com" -TargetPath "OU=Managed,DC=Fabrikam,DC=Com"`

Force GP-Update 

"Invoke-GPUpdate –RandomDelayInMinutes 0"
