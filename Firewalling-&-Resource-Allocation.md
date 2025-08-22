We're breaking our virtual resources to two parts:
* 'dev' tier
* 'mgd' tier
* 'live' tier

## Expected Firewall Rules
- All tiers can interact with the internet.
- 'dev' tier cannot interact with 'mgd'.
- 'live' tier cannot interact with any.
- 'mgd' tier can interact with every.

An NginX resource will sit between the 3 tiers to handle routing.
> TODO: See if a separate NginX can be used for the live tier.

## Expected IPSets
- Each IPSet for 'dev', 'live', 'mgd'.

## Expected Resource Groups/ Proxmox-Level
- 'dev-sg' or unlabelled - Full access to everything.
- 'mgd-sg' - Heavily restricted access.
