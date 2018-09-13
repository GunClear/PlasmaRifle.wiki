# The GunClear Token

The GunClear tokens is an ERC 721-compatible, non-fungible token uniquely representing your firearm in the GunClear ecosystem. The `tokenId` is the `sha256` hash of the firearm's serial number, and a `nonce` representing the number of times the asset has been tokenized.

The `nonce` is an important concept as it allows firearm owners who loose access to their private keys for their account to re-onboard their asset through the GunClear system after an internal claims process with GunClear. The unique combination of the nonce and the firearm's serial number also allows the GunOwner to psuedo-anonymize their firearm