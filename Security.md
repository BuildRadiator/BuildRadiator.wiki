## Locked to certain TCP/IP addresses.

Both for posting of status updates, and for seeing the radiator in a browser, it is possible to lock out all unapproved TCP/IP addresses. This can happen at [radiator creation time](Creating-a-radiator#a-radiator-that-is-locked-down-to-certain-tcpip-addresses), or [afterwards](Changing-the-restricted-IP-addresses-after-creation).

## Obscure URL

Each radiator is created with a random 18 chars and digits code:  

`https://buildradiator.org/r# bv5bp39e4hg61cm580 /Build_Radiator_DotOrg_Master`

There's no way to list the code of the radiators.

## Updates can only happen if a secret is passed up

There's a nine char and digit secret that the CI job must pass to BuildRadiator.org when posting build/step updates.  This is only created at radiator creation time.
