# PetRenamer Taiwan API 13 branch

`api13` keeps Glyceri/FFXIVPetRenamer at its last Dalamud API 13 revision for the Taiwan client (game 7.3), plus the changes in `docs/TW_API13_CHANGES.md`. Read that record before changing this branch.

## Invariants

- Every `ClientLanguage` switch needs a `ClientLanguage.TraditionalChinese` arm: the default arm is English, whose patterns never match Taiwan game text. Taiwan patterns come from the Taiwan client's own sheets, never from a translation.
