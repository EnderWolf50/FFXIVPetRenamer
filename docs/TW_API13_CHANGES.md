# PetRenamer Taiwan API 13 maintenance

## Lineage

- Upstream: <https://github.com/Glyceri/FFXIVPetRenamer> (remote `upstream`, default branch `main`). Fork: <https://github.com/EnderWolf50/FFXIVPetRenamer> (remote `origin`, default branch `api13`).
- Base: `2f33dae2e657e30366d416cb0c035e9fc1ef4a80` ("Merge branch 'Release2.7.1.0'", 2025-11-26), tag `2.7.1.0`. At this commit `PetRenamer/PetRenamer.csproj` uses `Dalamud.NET.Sdk/13.0.0`, `net9.0-windows7.0`, `Version` `2.7.1.0`, and lockfile restore.
- Evidence: the next upstream commit moving `Dalamud.NET.Sdk` is `1b29233` ("Merge branch 'Develop'", 2025-12-19), whose first parent is the base. It moves the SDK from `13.0.0` to `14.0.1`, the target framework to `net10.0-windows7` and `Version` to `2.8.0.0`; its merged branch carries "API 14, Added quickPanel context menu" (`97a9d3b`).
- Submodules: none.
- Other remotes compared: none. No Traditional Chinese fork of the plugin was found (cycleapple has none).
- Local commits on `api13`: `86e4c13` (Taiwan client text), then this record and `AGENTS.md`.

## Changes

The Taiwan runtime reports `ClientLanguage.TraditionalChinese`. Upstream's language switches send it to their English default arm, so these features read English text the Taiwan client never shows. Each Taiwan pattern comes from the Taiwan client's sheets (raw rows read with Lumina, placeholders included), matched to upstream's English and Japanese patterns by sheet and row on xivapi.

- `PetRenamer/PetNicknames/Chat/ChatElements/PetGlamourChat.cs`: `/petmirage` messages. Added `ClientLanguage.TraditionalChinese` arms with `changeRegexTw` (LogMessage 3840, `下一次召喚的<string(lstr1)>外貌變更為<string(lstr2)>。`), `resetRegexTw` (LogMessage 3841, `下一次召喚的<string(lstr1)>外貌恢復為原樣。`) and `fullRegexTw` (Addon 3569, `目前的召喚獸外貌設定如下`, English "Pet glamour settings").
- `PetRenamer/PetNicknames/Hooking/HookElements/IslandHook.cs`: Island Sanctuary owner detection from the `SelectYesno` prompt. Added arms with `fullRegexTw` (`custom/007/CtsMjiEntrance_00798` row 4, `要前往你的小島嗎？`, English "Travel to your island?") and `visitRegexTw` (Addon 15310, `確定要前往<string(lstr1)>的小島嗎？`, English "Travel to UNKNOWN's island?"). Without them every island visit raises the "unable to resolve the owner of this island" warning.
- `PetRenamer/PetNicknames/Services/ServiceWrappers/SheetsWrapper.cs`: `traditionalChineseNames` for `NameToSoftSkeletonIndex`, in upstream's order Carbuncle, Garuda-Egi, Titan-Egi, Ifrit-Egi, Eos: Pet rows 23, 29, 28, 27 and 6 (`卡邦庫爾`, `迦樓羅-艾基`, `泰坦-艾基`, `伊弗利特-艾基`, `朝日小仙女`). The glamour handlers map the summoned pet's name to its class through this list.
- `PetRenamer/PetNicknames/Chat/ChatElements/EmoteChatElement.cs`: `LanguageIsJapanese` also holds for `TraditionalChinese`, so emote text replaces a pet name without the `\b` word-boundary check. In .NET every CJK character is a word character, so a name embedded in Chinese text has no `\b` around it, the same reason upstream skips the check for Japanese.

Bug fix, not language-specific:

- `PetRenamer/PetNicknames/Hooking/HookElements/NamePlateHook.cs`: clearing a nickname (the Ctrl+Shift eraser) or turning off nameplates left the old nickname on the pet's nameplate until the pet respawned. Upstream's `SetNameplate` only ever writes a nickname into `NamePlateInfo.Name` and returns early when there is none, and on game 7.3 the game keeps that string. The hook now remembers which pets' nameplates it renamed and, once the nickname is gone, writes the object's own `NameString` back and sets `NamePlateInfo.IsDirty` (offset 589 in the API 13 FFXIVClientStructs). Upstream's API 14+ code instead re-sets the name every frame with `IsDirty`, because there the game resets pet nameplates every frame.

LoporritSync compatibility: LoporritSync 1.13.0.0, the Traditional Chinese release, accepts PetNicknames only when `PetRenamer.Enabled` returns true and `PetRenamer.ApiVersion` returns major 3 with minor 1 or higher, and it listens on `PetRenamer.Ready`, `PetRenamer.Disposing` and `PetRenamer.PlayerDataChanged` (its `IpcCallerPetNames`, decompiled from the installed DLL). Upstream's IPC 4.0 (`91d60cb`, `e542930`, 2025-08-30, before the base) renamed those to `IsEnabled`, `OnReady`, `OnDisposing` and `OnPlayerDataChanged` and reports (4, 0), so Loporrit treated PetNicknames as missing. `PetRenamer/PetNicknames/IPC/IpcProvider.cs` now also provides the 3.x names (same handlers, same messages) and `ApiVersion` reports (3, 2), since the name is shared with 4.0. `GetPlayerData`, `SetPlayerData` and `ClearPlayerData` kept their names. A plugin that requires (4, x) would now see (3, 2); none of the installed plugins calls PetNicknames IPC besides LoporritSync.

Left as upstream (English fallback, still works): `PetSheetData.GetList` adds the English starters `the ` and empty to pet names, harmless for Chinese text.

Traditional Chinese interface (`docs/zh-tw-localization.md` in the home repo; strings and states in `docs/zh-TW-inventory.tsv`):

- `PetRenamer/Loc.cs`, `PetRenamer/Localization/zh-TW.json` (embedded in `PetRenamer.csproj`): the catalog route. `Loc.Init` runs right after `DalamudServices.Create` in `PetRenamerPlugin`, `Loc.Dispose` ends `Dispose`. `Loc.T` returns Chinese only while Dalamud's language is `tw`; switching Dalamud to English shows the original interface.
- `TranslatorSystem/Translator.cs` `GetTranslation` passes the English dictionary text through `Loc.T` only while `languageSettings` is `PetNicknamesLanguage.Default`; an explicit English choice keeps English, and an identifier the dictionary does not know (`Debug`) stays as is. The dictionary keys are unchanged. Every `GetLine` result is drawn (tooltips, labels, headers, notifications, command help, the context menu entry), none is compared or saved.
- Literals outside the dictionary (mode tooltips, `Loc.T`/`Loc.F` in `PetListWindow`, `PetRenameWindow`, `PetConfigWindow`, `PetnameCommand`, `IslandHook`), the `/petname help` text (command words, `<R, G, B>` and the example command stay English; the example pet name is the Taiwan name 小刺蝟 because the command matches names in the client language) and the `/petname` error messages printed by `PetnameCommand.OnCommand`. Import errors keep English `InvalidParseResult.Reason` (it is also logged) and translate it where `PetListWindow` shows it.
- Window titles use `Loc.Label`, so the ImGui window IDs and saved window state stay the English ones; popup and combo IDs are separate from the translated labels. Kept English: plugin names (Pet Nicknames, Penumbra), Ko-fi, the debug UI (P2), regexes and pet name lists (`PetGlamourChat`, `IslandHook`, `SheetsWrapper`, `StringHelperWrapper`), nicknames and the `[UNKNOWN]` default user name.
- `PetRenamer.json`: `Punchline` and `Description` are Chinese in place (`hardcoded`).
- Pet terms: `Minion` is 寵物 (Addon:8303) and `Battle Pet` is 召喚獸 (Pet, Addon:8588); the generic `Pet` is 寵物. `Homeworld` is 原始伺服器.
- Review fixes (Gemini 4 Neon review, `.local/zh_tw/review/FFXIVPetRenamer.tsv` of the home repo): all 9 suggestions applied, among them Battle Chat as 戰鬥訊息, Button Hover as 滑鼠移上時的按鈕, the `Splitlines` parse errors as 分割後的行數不足 N, and Soft Skeletons as 軟骨架 (glossary skeleton = 骨架). The settings combos (`PetConfigWindow.cs:110`, `:116`) draw their title and items with `Loc.Label`, so their ImGui IDs stay English. The collapsing headers and checkboxes fed by `Translator.GetLine` still take the translated text as their ID: `GetLine` has no English text to append, and their open state is not saved.

Survey for the Taiwan client, 2026-12-03:

- `python scripts/sigscan.py FFXIVPetRenamer` (home repo): 4 patterns, 0 missing.
- Fixed offsets of the plugin's own: `PetRenamer/PetNicknames/Hooking/Structs/PetNicknamesAddonAreaMap.cs` (`TooltipHoveredIndex` at 1864) and `PetNicknamesAddonNaviMap.cs` (at 14896). Not compared with anything; listed as in-game checks.

## Build and package

`$DALAMUD_HOME` (machine-local environment variable) points at the Taiwan Dalamud API 13 injector directory. Pass it explicitly as `DalamudLibPath`.

Build command, run from the repository root:

```bash
dotnet restore PetRenamer/PetRenamer.csproj --locked-mode "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
dotnet build PetRenamer/PetRenamer.csproj -c Release --no-restore "-p:DalamudLibPath=$DALAMUD_HOME/" --nologo
```

Last verified build: 2026-12-03, commit `86e4c13` (only this record and `AGENTS.md` sit on top):

- `DalamudApiLevel`: 13.
- `AssemblyVersion`: 2.7.1.0 in the DLL; published as 2.7.1.1 (`twPatch` 1, stamped by the home repo's `scripts/build_plugins.py`).
- Package: `PetRenamer/bin/Release/PetRenamer/latest.zip`.
- `latest.zip` SHA-256: `726f183d4b65ad38eb2ff66ed0aed5e4d4d01b7615d1eb0746368ab6dab068e8`.

## Runtime verification

Confirmed in game:

- 2026-12-04, build of `fd88715`: clearing a nickname with the Ctrl+Shift eraser puts the pet's own name back on its nameplate at once.

Pending in the Taiwan client:

- Load and reload the plugin; `/petname` opens the window. Give a minion and a Carbuncle or Eos a nickname: it shows on the nameplate, target bar, party list and the battle log.
- Hover a pet on the area map and the minimap: the tooltip shows the nickname (the fixed `TooltipHoveredIndex` offsets).
- `/召喚獸投影 迦樓羅-艾基 卡邦庫爾-紅寶石` then summon: the nickname of the glamoured pet still applies; `/召喚獸投影 迦樓羅-艾基` resets it. `/召喚獸投影` with no argument lists the settings: the list lines are read with upstream's two-space separator (`spacingRegex`), which the Taiwan list may not use.
- An emote aimed at a nicknamed pet shows the nickname in chat.
- Enter your own island, then someone else's: no "unable to resolve the owner of this island" warning, and nicknames on the island follow its owner. The visit pattern assumes the Taiwan prompt writes the name as `<first> <last>` with one space.
- Dalamud language `tw` (this machine's `LanguageOverride`): every window (Pet Rename, Pet List, Settings, Ko-fi), the header button tooltips, the mode tooltips, the settings labels, the notifications (export, import, unresolved island owner), the `/petname help` text and `/petname` errors, the context menu entry and the command help in `/xlhelp` show Chinese; the window titles show Chinese but keep their saved size and position. After switching Dalamud to English everything is English again, and the nicknames, user names and colours are unchanged. Not checked in game: the text widths in the fixed-size buttons and the `Pet Passport` name (no window uses it yet).

## Rebase policy

Do not fast-forward `api13` across the API 14 transition `1b29233`; the base is its first parent, so no newer upstream revision stays on API 13. Review and cherry-pick later upstream fixes individually, only once their API 13 compatibility is shown, and keep the Traditional Chinese arms above.
