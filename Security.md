## Locked to certain TCP/IP addresses.

Both for posting of status updates, and for seeing the radiator in a browser, it is possible to lock out all unapproved TCP/IP addresses. This can happen at [radiator creation time](Creating-a-radiator#a-radiator-that-is-locked-down-to-certain-tcpip-addresses), or [afterwards](Changing-the-restricted-IP-addresses-after-creation).

## Obscure URL

Each radiator is created with a random 18 chars and digits code:  

`https://buildradiator.org/r# bv5bp39e4hg61cm580 /Build_Radiator_DotOrg_Master`

There's no way to list the code of the radiators.

## Updates can only happen if a secret is passed up

There's a nine char and digit secret that the CI job must pass to BuildRadiator.org when posting build/step updates.  This is only created at radiator creation time.

## HTTPS only

The BuildRadiator.org site is not listening on HTTP, only HTTPS.

## Radiator's name is client side only

The Radiator's name is right of the `#` in the URL which is not passed to the server (HTTP's rules). [See here](Setting-the-title-and-expanding-step-codes-in-the-UI).

## Step names can be obscure in storage

You can store `1`, `2`, `3` on the server side as step IDs and on the client map those to `Compile`, `Test`, `Deploy`. Those step name mappings are to the right of the `#` in the URL which is not passed to the server (HTTP's rules). [See here](Setting-the-title-and-expanding-step-codes-in-the-UI).

