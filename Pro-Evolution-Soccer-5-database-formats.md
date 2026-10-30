This page describes the PC database resources in `0_text.afs` and the raw PC option file, `KONAMI-WIN32PES5OPT`.

All integer fields are little-endian. Child indices, record indices and roster slots are zero-based. Offsets in structure tables are relative to the start of the structure. Option-file offsets refer to the fully decoded file. Runtime addresses refer to the 32-bit PC executable with an image base of `0x400000`.

`u8`, `u16` and `u32` denote unsigned integers of 1, 2 and 4 bytes. Unknown fields have a known location and size but an unresolved purpose. Their values must be preserved when editing a file.

## Database organization

The resources below contain the default database in `0_text.afs`. The six chunk directories contain separately compressed tables, each storing a different part of the database. `pd_data_license.bin` is a raw table with its own header.

| AFS index | Resource | Storage | Children | Contents |
| ---: | --- | --- | ---: | --- |
| 17 | [`teams_db.bin`](#teams_dbbin) | PES chunk directory | 6 | Default team properties |
| 18 | [`boots.bin`](#bootsbin) | PES chunk directory | 1 | Boot data |
| 19 | [`uni_db.bin`](#uni_dbbin) | PES chunk directory | 5 | Uniform bundles |
| 22 | [`players_db.bin`](#players_dbbin) | PES chunk directory | 7 | Players, rosters, shirt numbers and Master League economy defaults |
| 23 | [`empty_db_file.bin`](#empty_db_filebin) | PES chunk directory | 3 | Empty tables |
| 24 | [`formation.bin`](#formationbin) | PES chunk directory | 3 | Compact formation defaults |
| 25 | [`pd_data_license.bin`](#pd_data_licensebin) | Raw `WEPLDATA` table | - | Player name, strip-name and commentary variants |

The option file stores editable database state, settings, graphics and additional save data. It is not a concatenation of these resources. Some tables share their serialized layout with option-file regions; others are expanded or constructed during initialization.

### Team IDs and table indices

| Data | Ordinary team range | Record selection |
| --- | --- | --- |
| National uniform bundle | 0-63 | `national_base + 352 * team_id` |
| Club identity record | 64-201 | `club_base + 140 * (team_id - 64)` |
| Club uniform bundle | 64-201 | `club_kit_base + 544 * (team_id - 64)` |
| Editable formation | 0-201 | `formation_base + 628 * team_id` |

Team IDs 242 and 243 use separate Master League objects. Uniform data for teams 219 and 220 uses two special 248-byte bundles. These exceptions do not change the ordinary table layouts. Roster indices, editor list indices and game team IDs are not interchangeable.

## PES chunk container

### Chunk header

Each chunk starts with a 32-byte header.

| Offset | Type | Field |
| ---: | --- | --- |
| 0x00 | u16 | Type: `0x0600` directory, `0x0000` file |
| 0x02 | u8 | Compression: 0 = raw, 1 = zlib |
| 0x03 | u8 | Unknown |
| 0x04 | u32 | Stored payload size, excluding the header |
| 0x08 | u32 | Decompressed size for a compressed chunk |
| 0x0C | u32 | Unknown |
| 0x10 | u32[4] | Scrambling/checksum parameters |
| 0x20 | byte[] | Payload |

The six chunk-directory resources listed above use an uncompressed directory and independently compressed file children. Their scrambling parameters are zero. Chunk scrambling is separate from option-file encryption.

### Directory payload

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u32 | Child count |
| 4 | u32 | Offset of the child-offset array; normally 8 |
| 8 | u32[count] | Child offsets relative to the directory payload |

A child offset of zero means that the slot is absent. A present compressed child may decompress to zero bytes. Child starts are aligned to 16 bytes. The directory does not contain the semantic names of its tables; their roles are determined by the resource and child indices.

## `teams_db.bin`

| Child | Size | Layout | Purpose |
| ---: | ---: | --- | --- |
| 0 | 976 | 244 x 4 bytes | Default team background colors |
| 1 | 244 | 244 x u8 | Two packed palette indices per team |
| 2 | 244 | 244 x u8 | Default stadium IDs |
| 3 | 976 | 244 x u32 | Indices into a background/property lookup |
| 4 | 952 | 238 x 4 bytes | Team property values; encoding unresolved |
| 5 | 244 | 244 x u8 | Team property values; purpose unresolved |

Child 0 supplies the initial values of club background colors at offsets 124 and 128. The first three bytes are R, G and B; the fourth byte is preserved.

Child 1 corresponds to club offset 132. The low and high nibbles are independent palette indices. Their use in stadium and crowd textures supports a supporter-color interpretation. The palette IDs range from 0 to 14 in the color-selection menu, with this display order:

`0, 8, 7, 5, 1, 9, 11, 10, 3, 2, 14, 13, 6, 4, 12`

The RGB colors associated with those IDs are unresolved. Child 2 corresponds to club offset 133. Child 4 contains only 238 serialized entries; it must not be extended to 244 entries solely to match the other tables.

Child 5 contains the following values in the PC defaults: `0-10, 13, 14, 16, 17, 18`. This is an observed set, not an established allowed-value range.

Club names are not stored in this resource. Default names come from executable/localized name tables; editable club names are stored in option-file club records.

## `players_db.bin`

| Child | Size | Layout | Option-file offset |
| ---: | ---: | --- | ---: |
| 0 | 607,104 | 4,896 x 124-byte player records | 36,872 |
| 1 | 3,404 | National roster player IDs, u16 | 664,054 |
| 2 | 9,280 | Club/other roster player IDs, u16 | 667,458 |
| 3 | 1,702 | National roster shirt numbers, u8 | 657,712 |
| 4 | 4,640 | Club/other roster shirt numbers, u8 | 659,414 |
| 5 | 64 | 32 x u16 candidate player IDs; purpose unresolved | - |
| 6 | 19,580 | 4,895 x packed four-byte Master League economy entries | - |

The option file reserves 5,000 main player records and 184 created-player records. Main player IDs select main records directly. Created-player IDs start at `0x8000` and select record `player_id - 0x8000` in the created-player table.

National roster storage has 1,702 slots, equivalent to 74 groups of 23. This capacity is not itself a list of playable teams: roster handling includes special groups and shorter squads. Club/other roster storage has 145 groups of 32 slots. Shirt-number tables run in parallel with the roster-ID tables.

### Child 5: candidate player-ID list

Size: **64 bytes**. Interpreted as 32 little-endian u16 slots, it contains these ten nonzero values in order:

`1022, 4531, 1352, 1023, 631, 599, 185, 321, 2929, 2739`

The ten nonzero entries resolve as follows. Names and memberships come from the supplied game data; club aliases are preserved as written.

| Slot | Player ID | Game name | Nationality | Position | Club / national squad |
| ---: | ---: | --- | --- | --- | --- |
| 0 | 1022 | Pinilla (alternate: Pirida) | Chile | CF | Esportiva; Chile |
| 1 | 4531 | Legus | France | AM | WE United |
| 2 | 1352 | Solqueras | Brazil | AM | Classic Brazil |
| 3 | 1023 | Salas | Chile | CF | Chile |
| 4 | 631 | Ibrahimovic | Sweden | CF | Juventus; Sweden |
| 5 | 599 | Casillas | Spain | GK | R. Madrid; Spain |
| 6 | 185 | Barthez | France | GK | Bouches du Rhone; France |
| 7 | 321 | Montella | Italy | CF | A.S. Roma; Italy |
| 8 | 2929 | Belaid | France | AM | Inter |
| 9 | 2739 | Schulz | Germany | WB | Weser |

Pinilla has no stored player name in child 0. Its name is resolved from [`pd_data_license.bin`](#pd_data_licensebin) at `0_text.afs`, index 25, whose two name variants are Pinilla and Pirida. The other nine names are stored directly in their player records. Legus is a WE United roster entry; Solqueras is a Classic Brazil roster entry. This mixed membership does not establish a purpose for the list.

The remaining 22 words are zero. All ten nonzero values select valid records in child 0. This supports a player-ID interpretation, but the list's purpose and whether the zeros are unused slots or trailing padding remain unresolved.

No child-5 destination registration was identified among all 46 direct calls to the database loader's destination setter in the supplied PC executable. The ordinary initialization paths register children 0-4; Master League additionally registers child 6 under its mode condition. The shared callback at `0x8EF260` inflates a child only when its destination is registered, then frees the resource. No semantic child-5 reader was identified in these paths.

The name/membership lookup above is documentation derived from other tables. The CSV presents the 32 words as `player_id_candidate`, preserving every zero. That column name explicitly marks the interpretation as provisional; it does not establish a team, position, animation or other role for the list.

### Child 6: Master League player economy defaults

Size: **19,580 bytes**, consisting of **4,895 little-endian u32 entries**. Entry 0 belongs to player ID 1; entry 4,894 belongs to player ID 4,895. The player ID is implicit in the position and is not stored inside an entry.

`entry_offset = 4 * (player_id - 1)`

Master League initialization at `0xA01090` registers child 6 in loader slot 6 when selector `0x9E4940` returns 2. Its destination is the work bank returned by `0xA295F0`, plus 400,264 bytes. In the supplied executable the bank is at `0x39A0358`, so the loaded prefix begins at `0x3A01EE0`. These are runtime bank offsets/addresses, rather than offsets in the ordinary PC option file.

The accessor at `0xA05550` returns `bank + 400260 + 4 * player_id`, which independently confirms the one-based player mapping. The runtime accessor admits IDs through 5,000, including ID 0, while this resource supplies only the ID 1-4,895 prefix. It does not contain a record for player ID 0 or the option file's additional player slots.

Each entry is packed as follows. Bit 0 is the least significant bit of byte 0.

| Byte offset | First bit | Bit count | Meaning | Possible stored values | Observed defaults |
| ---: | ---: | ---: | --- | --- | --- |
| 0 | 0 | 7 | Base valuation coefficient | 0-127 capacity | Every value from 12 through 49 |
| 0 | 7 | 2 | Transfer-negotiation category | 0-3 | All four codes |
| 1 | 1 | 1 | Valuation adjustment is positive | 0 subtract; 1 add | 0 |
| 1 | 2 | 11 | Valuation adjustment magnitude | 0-2047 capacity | 0 |
| 2 | 5 | 11 | Unknown/reserved | 0-2047 capacity; meaning unresolved | 0 |

The base coefficient and category are copied into a two-byte-per-player runtime cache by `0xA013F0`. The supplied decompilation folds this helper into `0xA01780`; the executable contains a tail jump from `0xA01780` to the actual helper entry. Getters `0xA01450` and `0xA01470` read the cached coefficient and category.

The coefficient contributes to the valuation calculation at `0xA05830`, alongside age, growth curve, player class and performance-related data. Other routines derive monetary/point values from that result. It is a coefficient, not a stored final transfer fee or salary amount.

The category is used by negotiation routines `0xA085A0` and `0xA094D0`, and by candidate selection at `0xA25B90`. The negotiation calculation can select state-dependent multipliers such as 0.5, 1.0 and 2.0. The four codes' exact in-game descriptions have not been established; they should not be labelled as a simple ascending difficulty scale.

`0xA01B00` compares an ability-based valuation of default player data with the current option/player data. It writes the correction's direction to bit 9 and its magnitude to bits 10-20. `0xA05830` applies that signed correction to the calculated value. Thus option-file ability changes can affect this Master League state without child 6 being a direct table in the ordinary option file. Bits 21-31 are preserved and remain unresolved.

The CSV contains only the five packed fields above. Its row order supplies the player mapping; no generated player-ID, source-offset, raw-word or joined-name columns are added.

### Player record

Record size: **124 bytes**. Child 0 has 4,896 records. The same layout is used by the option file's main and created-player tables.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 32 | Null-terminated UTF-16LE player name; up to 15 characters plus terminator |
| 32 | 16 | Null-terminated name on strip; up to 15 bytes plus terminator; ASCII in the default table |
| 48 | 2 | Commentary-name ID, little-endian u16; `0xFFFF` requests the default |
| 50 | 1 | Name edit flags in bits 0-2; bits 3-7 unresolved |
| 51 | 1 | License-name variant selector; observed codes 0, 1 and 2 |
| 52 | 36 | Packed abilities, positions, motions, celebrations, growth curve and flags |
| 88 | 36 | Packed demographics, face, hair, physique, equipment and context/preview shirt number |

A blank stored name or name-on-strip does **not** imply an unused player. The game can obtain names and commentary IDs from its separate license-data table. The CSV preserves the stored string and does not substitute a name from another table.

The separate [`pd_data_license.bin`](#pd_data_licensebin) resource supplies two variants of each licensed player's name, name on strip and commentary ID. The player record's selector at byte 51 and the getter context determine which variant is used; the resource layout and selection rules are described in its section below.

Packed values can span several bytes. In the tables below, **Byte offset** is relative to the start of the 124-byte record, **First bit** is the starting bit within that byte, and **Bit count** is the number of consecutive bits occupied by the value. Bit 0 is the least significant bit. A value continues into the next byte after bit 7.

For example, nationality starts at byte 110, bit 2, and occupies nine bits: bits 2-7 of byte 110 and bits 0-2 of byte 111. The record contains values rather than field identifiers. The meaning column uses the game's menu wording where applicable and descriptive labels for other confirmed uses. Unknown ranges remain explicitly labelled Unknown. These labels are not symbols recovered from the executable.

Game appearance routines work from **record +52**: their dword 9 is full-record offset 88, and dword 17 is offset 120.

### Complete player record layout

Possible values give normal menu limits where confirmed. A range marked "storage" is only the bit capacity, not proof that every value is valid in the game. Observed codes cover all 4,896 default records, including record 0 and unused/template records; they can therefore differ from normal menu limits. Ranges with a distinct-value count are summaries, not a claim that every intermediate value occurs.

| Byte offset | First bit | Bit count | Meaning | Possible values | Observed codes (defaults) | Interpretation |
| ---: | ---: | ---: | --- | --- | --- | --- |
| 0 | 0 | 256 | Player name | Up to 15 UTF-16 code units plus terminator | 208 blank; 4688 nonblank | 32-byte UTF-16LE string; blank requests fallback |
| 32 | 0 | 128 | Name on strip | Up to 15 bytes plus terminator | 208 blank; 4688 nonblank | 16-byte string; blank requests fallback |
| 48 | 0 | 16 | Commentary name ID | 0-65535 storage; 65535 = fallback | 3036-65535 (2558 distinct) | 65535 = default/license-data fallback |
| 50 | 0 | 1 | Name edited | 0 or 1 | 0 | 0 default; 1 edited |
| 50 | 1 | 1 | Shirt name edited | 0 or 1 | 0 | 0 default; 1 edited |
| 50 | 2 | 1 | Commentary name edited | 0 or 1 | 0 | 0 default; 1 edited |
| 50 | 3 | 5 | Unknown | 0-31 storage; game limits unconfirmed | 0 | Purpose unresolved |
| 51 | 0 | 8 | License-name variant selector | 0-255 storage; branch tests equality to 1 | 0, 1, 2 | Context-dependent branch on value 1 |
| 52 | 0 | 1 | Foot | 0 right; 1 left | 0, 1 | 0 = right foot; 1 = left foot |
| 52 | 1 | 4 | Free kick style | Codes 0-8; display 1-9 | 0, 1, 2, 3, 4, 5, 6, 7, 8 | Displayed value = code + 1 |
| 52 | 5 | 3 | Penalty kick style | Codes 0-4; display 1-5 | 0, 1, 2, 3, 4 | Displayed value = code + 1 |
| 53 | 0 | 2 | Dribble style | Codes 0-3; display 1-4 | 0, 1, 2, 3 | Displayed value = code + 1 |
| 53 | 2 | 2 | Drop kick style | Codes 0-3; display 1-4 | 0, 1, 2, 3 | Displayed value = code + 1 |
| 53 | 4 | 4 | Registered position | 0,2-12; 13 = unassigned sentinel | 0, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 | Stored value |
| 54 | 0 | 7 | Attack | 1-99 (menu) | 15-99 (78 distinct) | Stored value |
| 54 | 7 | 7 | Defence | 1-99 (menu) | 13-99 (82 distinct) | Stored value |
| 55 | 6 | 1 | GK position eligibility | 0 or 1 | 0, 1 | Stored value |
| 55 | 7 | 1 | CWP position eligibility | 0 or 1 | 0, 1 | Stored value |
| 56 | 0 | 7 | Balance | 1-99 (menu) | 55-98 (42 distinct) | Stored value |
| 56 | 7 | 7 | Stamina | 1-99 (menu) | 43-98 (54 distinct) | Stored value |
| 57 | 6 | 7 | Top speed | 1-99 (menu) | 33-99 (50 distinct) | Stored value |
| 58 | 5 | 7 | Acceleration | 1-99 (menu) | 41-99 (47 distinct) | Stored value |
| 59 | 4 | 1 | CBT position eligibility | 0 or 1 | 0, 1 | Stored value |
| 59 | 5 | 1 | SB position eligibility | 0 or 1 | 0, 1 | Stored value |
| 59 | 6 | 1 | DM position eligibility | 0 or 1 | 0, 1 | Stored value |
| 59 | 7 | 1 | WB position eligibility | 0 or 1 | 0, 1 | Stored value |
| 60 | 0 | 7 | Response | 1-99 (menu) | 42-99 (50 distinct) | Stored value |
| 60 | 7 | 7 | Agility | 1-99 (menu) | 47-99 (46 distinct) | Stored value |
| 61 | 6 | 7 | Dribble accuracy | 1-99 (menu) | 25-99 (70 distinct) | Stored value |
| 62 | 5 | 7 | Dribble speed | 1-99 (menu) | 33-97 (63 distinct) | Stored value |
| 63 | 4 | 1 | CM position eligibility | 0 or 1 | 0, 1 | Stored value |
| 63 | 5 | 1 | SM position eligibility | 0 or 1 | 0, 1 | Stored value |
| 63 | 6 | 1 | AM position eligibility | 0 or 1 | 0, 1 | Stored value |
| 63 | 7 | 1 | WG position eligibility | 0 or 1 | 0, 1 | Stored value |
| 64 | 0 | 7 | Short pass accuracy | 1-99 (menu) | 31-99 (65 distinct) | Stored value |
| 64 | 7 | 7 | Short pass speed | 1-99 (menu) | 36-95 (55 distinct) | Stored value |
| 65 | 6 | 7 | Long pass accuracy | 1-99 (menu) | 31-99 (63 distinct) | Stored value |
| 66 | 5 | 7 | Long pass speed | 1-99 (menu) | 35-97 (54 distinct) | Stored value |
| 67 | 4 | 1 | SS position eligibility | 0 or 1 | 0, 1 | Stored value |
| 67 | 5 | 1 | CF position eligibility | 0 or 1 | 0, 1 | Stored value |
| 67 | 6 | 2 | Favoured side | 0 right; 1 left; 2 both; 3 unconfirmed | 0, 1, 2 | 0 right; 1 left; 2 both; 3 unresolved |
| 68 | 0 | 7 | Shot accuracy | 1-99 (menu) | 21-98 (75 distinct) | Stored value |
| 68 | 7 | 7 | Shot power | 1-99 (menu) | 39-99 (50 distinct) | Stored value |
| 69 | 6 | 7 | Shot technique | 1-99 (menu) | 23-99 (76 distinct) | Stored value |
| 70 | 5 | 7 | Free kick accuracy | 1-99 (menu) | 20-99 (78 distinct) | Stored value |
| 71 | 4 | 1 | Dribbling special ability | 0 or 1 | 0, 1 | Stored value |
| 71 | 5 | 1 | Tactical dribble special ability | 0 or 1 | 0, 1 | Stored value |
| 71 | 6 | 1 | Positioning special ability | 0 or 1 | 0, 1 | Stored value |
| 71 | 7 | 1 | Reaction special ability | 0 or 1 | 0, 1 | Stored value |
| 72 | 0 | 7 | Curling | 1-99 (menu) | 22-98 (76 distinct) | Stored value |
| 72 | 7 | 7 | Header | 1-99 (menu) | 27-99 (70 distinct) | Stored value |
| 73 | 6 | 7 | Jump | 1-99 (menu) | 46-99 (49 distinct) | Stored value |
| 74 | 5 | 3 | Unknown gameplay decision parameter | 0-7 storage; meaning unresolved | 1, 2, 3, 4, 5, 6, 7 | Read separately by gameplay action-selection code; exact meaning unresolved |
| 75 | 0 | 4 | Unknown | 0-15 storage; meaning unresolved | 0 | Separate four-bit copy in the runtime builder; purpose unresolved |
| 75 | 4 | 1 | Playmaking special ability | 0 or 1 | 0, 1 | Stored value |
| 75 | 5 | 1 | Passing special ability | 0 or 1 | 0, 1 | Stored value |
| 75 | 6 | 1 | Scoring special ability | 0 or 1 | 0, 1 | Stored value |
| 75 | 7 | 1 | 1-1 Scoring special ability | 0 or 1 | 0, 1 | Stored value |
| 76 | 0 | 7 | Technique | 1-99 (menu) | 30-99 (64 distinct) | Stored value |
| 76 | 7 | 7 | Aggression | 1-99 (menu) | 28-99 (64 distinct) | Stored value |
| 77 | 6 | 7 | Mentality | 1-99 (menu) | 44-98 (47 distinct) | Stored value |
| 78 | 5 | 7 | Goal keeping skills | 1-99 (menu) | 0-98 (34 distinct) | Stored value |
| 79 | 4 | 1 | Post player special ability | 0 or 1 | 0, 1 | Stored value |
| 79 | 5 | 1 | Lines special ability | 0 or 1 | 0, 1 | Stored value |
| 79 | 6 | 1 | Middle shooting special ability | 0 or 1 | 0, 1 | Stored value |
| 79 | 7 | 1 | Side special ability | 0 or 1 | 0, 1 | Stored value |
| 80 | 0 | 7 | Team work ability | 1-99 (menu) | 4-99 (54 distinct) | Stored value |
| 80 | 7 | 3 | Consistency | Codes 0-7; display 1-8 | 1, 2, 3, 4, 5, 6, 7 | Displayed value = code + 1 |
| 81 | 2 | 3 | Condition/fitness | Codes 0-7; display 1-8 | 1, 2, 3, 4, 5, 6, 7 | Displayed value = code + 1 |
| 81 | 5 | 3 | Weak foot accuracy | Codes 0-7; display 1-8 | 1, 2, 3, 4, 5, 6, 7 | Displayed value = code + 1 |
| 82 | 0 | 3 | Weak foot frequency | Codes 0-7; display 1-8 | 1, 2, 3, 4, 5, 6, 7 | Displayed value = code + 1 |
| 82 | 3 | 2 | Injury tolerance | 0=C; 1=B; 2=A | 0, 1, 2 | 0 = C; 1 = B; 2 = A |
| 82 | 5 | 1 | Centre special ability | 0 or 1 | 0, 1 | Stored value |
| 82 | 6 | 1 | Penalties special ability | 0 or 1 | 0, 1 | Stored value |
| 82 | 7 | 1 | 1-Touch pass special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 0 | 1 | Outside special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 1 | 1 | Marking special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 2 | 1 | Sliding special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 3 | 1 | Covering special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 4 | 1 | D-Line special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 5 | 1 | Penalty stopper special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 6 | 1 | 1-on-1 stopper special ability | 0 or 1 | 0, 1 | Stored value |
| 83 | 7 | 1 | Long throw special ability | 0 or 1 | 0, 1 | Stored value |
| 84 | 0 | 1 | Unknown | 0 or 1 | 0, 1 | Purpose unresolved |
| 84 | 1 | 7 | Goal celebration 1 | 0 none; menu 1-47 or 1-73, depending on state | 0-73 (66 distinct) | 0 = none; otherwise animation ID |
| 85 | 0 | 7 | Goal celebration 2 | 0 none; menu 1-47 or 1-73, depending on state | 0-73 (34 distinct) | 0 = none; otherwise animation ID |
| 85 | 7 | 2 | Unknown player class/tier code | 0-3; meaning unresolved | 0, 1, 2, 3 | Read by match and Master League calculations; exact meaning unresolved |
| 86 | 1 | 6 | Growth-curve ID | 1-56 classified curves; 0 falls back to first category | 0-56 (57 distinct) | Classified through six curve-ID lists |
| 86 | 7 | 1 | Attributes edited flag | 0 or 1 | 0 | Stored value |
| 87 | 0 | 8 | Unknown | 0-255 storage; game limits unconfirmed | 0 | Purpose unresolved |
| 88 | 0 | 6 | Height | Menu codes 0-57; 148-205 cm | 12-55 (43 distinct) | Height in cm = code + 148 |
| 88 | 6 | 7 | Weight | Height-dependent menu interval; 0-127 storage | 52-102 (48 distinct) | Stored value |
| 89 | 5 | 3 | Unknown | 0-7 storage; game limits unconfirmed | 0, 1, 2, 3, 4, 5, 6, 7 | Purpose unresolved |
| 90 | 0 | 1 | Unknown | 0 or 1 | 0, 1 | Purpose unresolved |
| 90 | 1 | 2 | Skin color | Menu codes 0-3 | 0, 1, 2, 3 | UI uses code + 1 |
| 90 | 3 | 4 | Head height | Menu codes 0-14 | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 | Centered at 7 |
| 90 | 7 | 4 | Head width | Menu codes 0-14 | 0-14 (15 distinct) | Centered at 7 |
| 91 | 3 | 4 | Neck width | Menu codes 0-14 | 0, 5, 6, 7, 8, 9, 10, 11, 12 | Code - 7 |
| 91 | 7 | 1 | Shirt tuck selection | Menu codes 0-1 | 0 | 0 normal/No; 1 always untucked |
| 92 | 0 | 11 | Hair ID | 0-2047 storage; valid IDs depend on hair table | 0-1288 (742 distinct) | Index into 8-byte hair-definition table |
| 93 | 3 | 6 | Hair color pattern | 0-61 patterns; 62 custom RGB; 63 unconfirmed | 0-62 (33 distinct) | 0..61 patterns; 62 custom RGB |
| 94 | 1 | 2 | Eye color 1 | Menu codes 0-2 | 0, 1, 2 | UI uses code + 1 |
| 94 | 3 | 4 | Eye color 2 | Menu codes 0-11; storage0-15 | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11 | Six color groups with two variants; see reference |
| 94 | 7 | 7 | Facial hair type | Menu codes 0-116 | 0-116 (109 distinct) | 0 = none; nonzero type code |
| 95 | 6 | 2 | Sleeve selection | 0 seasonal; 1 short; 2 long; 3 unconfirmed | 0, 1, 2 | 0 seasonal/auto; 1 short; 2 long |
| 96 | 0 | 6 | Facial hair color | 0-61 patterns; 62 same as hair; 63 unconfirmed | 0-62 (27 distinct) | 0..61 patterns (UI code + 1); 62 = same as hair |
| 96 | 6 | 2 | Sunglasses type | Menu codes 0-2 | 0, 1 | 0 = none |
| 97 | 0 | 1 | Neck warmer | Menu codes 0-1 | 0, 1 | Season/weather-gated at runtime |
| 97 | 1 | 2 | Necklace type | Menu codes 0-2 | 0, 1, 2 | 0 = none |
| 97 | 3 | 3 | Necklace color | Menu codes 0-7 | 0, 1, 2, 3, 4 | UI uses code + 1 when enabled |
| 97 | 6 | 1 | Cap type | Menu codes 0-1 | 0 | Available for selected hair definitions |
| 97 | 7 | 2 | Wristband/tape selection | Menu codes 0-3 | 0, 1, 2, 3 | Two-side selection |
| 98 | 1 | 3 | Wristband color | Menu codes 0-7 | 0, 1, 2, 3, 4, 5 | UI uses code + 1 |
| 98 | 4 | 2 | Friendship bracelet type | Menu codes 0-2 | 0 | Two-side selection |
| 98 | 6 | 3 | Friendship bracelet color | Menu codes 0-7 | 0 | UI uses code + 1 |
| 99 | 1 | 4 | Boots type | Menu codes 0-8; available choices depend on unlock state | 0, 1, 2, 3, 4, 5, 6, 7, 8 | UI uses code + 1 |
| 99 | 5 | 2 | Boots color | Menu codes 0-3 | 0, 1, 2, 3 | UI uses code + 1 |
| 99 | 7 | 1 | Under-shorts type | Menu codes 0-1 | 0, 1 | 0 = none; 1 enabled |
| 100 | 0 | 3 | Under-shorts color | Menu codes 0-7 | 0, 1, 7 | Palette code |
| 100 | 3 | 9 | Face ID | 0-511 storage; skin/mode-dependent menu bound | 0-261 (206 distinct) | Skin/mode-dependent preset index |
| 101 | 4 | 1 | Socks tape | Menu codes 0-1 | 0, 1 | 0 no; 1 yes |
| 101 | 5 | 6 | Hair color R | 0-63 storage; game limits unconfirmed | 0-63 (41 distinct) | 6-bit channel; list renderer uses 63 - code |
| 102 | 3 | 6 | Hair color G | 0-63 storage; game limits unconfirmed | 0-63 (35 distinct) | 6-bit channel; list renderer uses 63 - code |
| 103 | 1 | 6 | Hair color B | 0-63 storage; game limits unconfirmed | 0-63 (38 distinct) | 6-bit channel; list renderer uses 63 - code |
| 103 | 7 | 1 | Gloves | Menu codes 0-1 | 0, 1 | Runtime gated by role and weather |
| 104 | 0 | 2 | Socks type | Menu codes 0-2 | 0, 1, 2, 3 | UI uses code + 1 |
| 104 | 2 | 4 | Neck length | Menu codes 0-14 | 3, 4, 5, 6, 7, 8, 9, 13 | Code - 7 |
| 104 | 6 | 4 | Chest measurement | Menu codes 0-14 | 5, 6, 7, 8, 9 | Code - 7 |
| 105 | 2 | 4 | Arm circumference | Menu codes 0-14 | 3, 4, 5, 6, 7, 8, 9 | Code - 7 |
| 105 | 6 | 4 | Waist circumference | Menu codes 0-14 | 4, 5, 6, 7, 8 | Code - 7 |
| 106 | 2 | 4 | Leg circumference | Menu codes 0-14 | 2, 5, 6, 7, 8, 9, 10, 11 | Code - 7 |
| 106 | 6 | 4 | Calf circumference | Menu codes 0-14 | 5, 6, 7, 8, 9, 10 | Code - 7 |
| 107 | 2 | 2 | Face mode | 0 build; 2 preset; 1 remapped legacy preset | 0, 1, 2 | 0 build face; 1 legacy preset index; 2 preset |
| 107 | 4 | 4 | Leg length | Menu codes 0-14 | 3, 4, 5, 6, 7, 8, 9, 10, 11, 12 | Code - 7 |
| 108 | 0 | 2 | Finger band | Menu codes 0-2 | 0, 1, 2, 3 | Runtime suppressed while gloves are active |
| 108 | 2 | 3 | Bandana color | Menu codes 0-7 | 0, 1, 2, 3, 4, 5, 7 | UI uses code + 1 when enabled |
| 108 | 5 | 4 | Shoulder height | Menu codes 0-14 | 0, 2, 3, 5, 6, 7, 8, 9, 10 | Code - 7 |
| 109 | 1 | 4 | Shoulder width | Menu codes 0-14 | 0, 1, 3, 4, 5, 6, 7, 8, 9, 10 | Code - 7 |
| 109 | 5 | 5 | Age | Codes 0-31; 15-46 years | 0-28 (28 distinct) | Age = code + 15 |
| 110 | 2 | 9 | Nationality | 0-511 storage; country-name domain 0-110 | 0-107 (106 distinct) | Nine-bit nationality code |
| 111 | 3 | 2 | Unknown | 0-3 storage; game limits unconfirmed | 0 | Purpose unresolved |
| 111 | 5 | 1 | Nationality override flag | 0 or 1 | 0 | Set when edited nationality is retained during default restoration; included in dirty-state check |
| 111 | 6 | 2 | Unknown | 0-3 storage; game limits unconfirmed | 0 | Purpose unresolved |
| 112 | 0 | 8 | Context/preview shirt-number code | 0-98 -> shirts1-99; 254/255 special | 0 | Displayed shirt number = code + 1; filled from roster for the current context |
| 113 | 0 | 3 | Sunglasses color | Menu codes 0-7 | 0, 1, 3 | UI uses code + 1 when enabled |
| 113 | 3 | 3 | Cap color | Menu codes 0-7 | 0, 2, 3, 4 | Available for selected hair definitions |
| 113 | 6 | 2 | Unknown | 0-3 storage; game limits unconfirmed | 0, 3 | Purpose unresolved |
| 114 | 0 | 8 | Unknown | 0-255 storage; game limits unconfirmed | 0, 3 | Purpose unresolved |
| 115 | 0 | 3 | Unknown | 0-7 storage; game limits unconfirmed | 0, 3 | Purpose unresolved |
| 115 | 3 | 5 | Eyes type | Codes 0-31; display 1-32 | 0-31 (32 distinct) | UI uses code + 1 |
| 116 | 0 | 3 | Eyes position | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 116 | 3 | 3 | Eyes angle | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 116 | 6 | 3 | Eyes length | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 117 | 1 | 3 | Eyes width | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 117 | 4 | 3 | Brows height | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 117 | 7 | 3 | Eyebrow spacing | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 118 | 2 | 3 | Brows angle | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 118 | 5 | 5 | Brows type | Codes 0-31; display 1-32 | 0-31 (32 distinct) | UI uses code + 1 |
| 119 | 2 | 3 | Cheeks type | Codes 0-7; display 1-8 | 0, 1, 2, 3, 4, 5, 6, 7 | UI uses code + 1 |
| 119 | 5 | 3 | Cheeks shape | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 120 | 0 | 3 | Nose type | Codes 0-7; display 1-8 | 0, 1, 2, 3, 4, 5, 6, 7 | UI uses code + 1; renderer combines with cheek type |
| 120 | 3 | 3 | Nose width | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 120 | 6 | 3 | Nose height | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 121 | 1 | 5 | Mouth type | Codes 0-19; display 1-20 | 0-19 (20 distinct) | Codes 0-19 in the supplied executable |
| 121 | 6 | 3 | Mouth position | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 122 | 1 | 3 | Mouth size | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 122 | 4 | 3 | Jaw type | Codes 0-7; display 1-8 | 0, 1, 2, 3, 4, 5, 6, 7 | UI uses code + 1 |
| 122 | 7 | 3 | Jaw width | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 123 | 2 | 3 | Jaw chin | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |
| 123 | 5 | 3 | Overall head position | Menu codes 0-6 | 0, 1, 2, 3, 4, 5, 6 | Edit model: code - 3; list renderer: 3 - code |

Registered-position codes use a different domain from formation-position codes. The registered-position list is: 0 GK, 1 unresolved, 2 CWP, 3 CBT, 4 SB, 5 DM, 6 WB, 7 CM, 8 SM, 9 AM, 10 WG, 11 SS, 12 CF. Code 13 is an unassigned-position sentinel used by the game updater; code 1 is not in its position-choice table.

### Name flags and additional basic settings


The three name flags are selected by masks 1, 2 and 4 at +50. They are updated independently when committing the player name, strip name or commentary selection. The nationality override flag is included in the game's edited-data check alongside `attributes_edited`.

#### Growth curves

`growth_curve_id` is a six-bit curve ID, not a growth-type enumeration. The menu groups IDs as follows:

| Menu growth type | Curve IDs |
| --- | --- |
| Early peak | 48, 22, 23, 35, 36, 37, 39 |
| Early/Lasting | 49, 6, 10, 11, 20, 21, 27, 40, 46, 50, 54, 55 |
| Standard | 1, 5, 8, 12, 14, 19, 24, 26, 34, 43 |
| Std/Lasting | 16, 2, 3, 7, 17, 31, 32, 33, 38, 42 |
| Late peak | 9, 4, 13, 15, 18, 28, 29, 47, 51 |
| Late/Lasting | 45, 25, 30, 41, 44, 52, 53, 56 |

The classifier falls back to the first group for an ID absent from these lists. A CSV contains the stored curve ID only.

### Packed player appearance

The complete layout above includes the appearance fields unpacked by the PC game's appearance editor. An unavailable or hidden control can still have stored bits.


#### Appearance code domains

- `face_mode`: 0 selects the build-face controls; 2 selects preset faces. Mode 1 is converted through a preset remapping table before editing. `face_id` depends on face mode and skin color; it is not a universal face number.
- `eye_color_2`: the ordinary codes 0-11 select six pairs: black, dark gray, brown, light blue, blue and green. The family is `code // 2` and its variant is `code % 2 + 1`. Other four-bit codes have no confirmed normal menu interpretation.
- `hair_id`: indexes an eight-byte hairstyle definition. The menu's family, shape, front, volume, darkness and bandana-type controls are obtained from that definition. They are not independent fields in the player record. Hair color pattern 62 selects the custom RGB channels; ordinary pattern numbers are stored one below their menu number. Facial-hair color 62 means "Same as hair".
- The ten physique controls are centered at raw code 7. Body type is derived by comparing those ten values against eight presets; a nonmatching set selects the custom state. No independent `body_type` column is exported. The separate four-bit range at +88, bit 13, remains unresolved even though it is copied with physique data.
- The small facial sliders are centered at raw code 3. The edit model unpacks `code - 3` and the inverse packer adds 3; the appearance-list rendering routine uses `3 - code` for these sliders. Their sign should therefore not be inferred from a screenshot alone. CSVs retain the code.
- Sleeve codes 0, 1 and 2 select seasonal/auto, always short and always long. Code 3 is not a confirmed normal menu choice. Accessory visibility also depends on hair, role, weather and other state: gloves and finger bands can be suppressed without changing the stored selection.
- Code width gives storage capacity, not necessarily a valid menu range. In particular, face options depend on skin/mode, and unlocked boots affect the available list.

### Player accessors and unresolved storage

The game uses a mixture of indexed getters/setters, packed-field operations and complete-record copies. An unknown field can have a confirmed reader without its football meaning being established.

- `0xABF600` reads the 30 visible numeric ability/rating fields by index. `0x952EA0` writes those fields. Neither exposes the unknown bits at bytes 74-75. `0x9531A0` restricts ordinary ability editing to 1-99 and the four eight-level ratings to codes 0-7. The setter itself masks to the stored width; it does not enforce the menu range.
- `0x957490` and `0x957540` unpack/pack basic settings. `0x9571D0` supplies their menu limits. `0x955AE0` and `0x954E60` unpack/pack appearance. `0x955FB0` obtains appearance limits from menu descriptors and dynamic helpers.
- Weight has no single fixed menu interval: `0x84E490` and `0x84E4F0` interpolate lower and upper bounds from height and a loaded parameter resource; `0x955FB0` converts those results to integer limits.
- The supplied executable's skin-specific count arrays all give 32 brow types, 32 eye types, 8 nose types, 8 cheek types, 20 mouth types and 8 jaw types. `0x9559A0` selects the array and `0x955FB0` subtracts one to obtain the maximum stored code.

The context/preview shirt-number code at byte 112 is filled by `0x90A6B0` from roster getter `0x8F8530`; `0x8F3A30` also fills it after copying a player record for preview. `0x904FC0` copies it to preview runtime data, and `0x905040` compares it. Actor construction at `0x621C00` adds one. Initialization at `0x8F8A30` uses 254; missing/unsupported roster contexts can use 255. All default records contain zero here, which is a placeholder rather than each player's permanent team number. Actual team numbers are stored in the separate roster-number tables.

The remaining **44 bits have an unresolved exact meaning**. The complete table retains all of them. The following summary combines adjacent ranges where code accesses them together:

| Byte offset | First bit | Bit count | Confirmed reader/writer or operation | Observed defaults |
| ---: | ---: | ---: | --- | --- |
| 50 | 3 | 5 | No field-specific semantic getter/setter identified; preserved with the record. Name-flag accessors use only bits 0-2. | 0 |
| 74 | 5 | 3 | `0x4DCCA0` copies mask `0x00E00000` in parameter dword 5. `0x790B00` reads the runtime value, including `14 * value` thresholds in action selection. No dedicated PC editor control identified. | 1-7 |
| 75 | 0 | 4 | `0x4DCCA0` copies a separate `0x0F000000` mask. No semantic consumer identified. This is not part of a single seven-bit ability. | 0 |
| 84 | 0 | 1 | `0x4DCCA0` copies the bit into runtime core dword 8; football meaning and a standalone accessor remain unresolved. | 0: 4,816 records; 1: 80 |
| 85 | 7 | 2 | Copied together by `0x4DCCA0`; read by match routines, `0x4E1230`, `0x614130` and Master League calculation `0xA05830`. The latter selects multipliers 20/30/40/50 from codes 0/1/2/3. "Class/tier" describes the operational role, not a confirmed menu name. | 0: 3,867; 1: 504; 2: 288; 3: 237 |
| 87 | 0 | 8 | No semantic getter/setter identified. Complete parameter copies retain it. Runtime core construction replaces the high bits of core dword 8 from nationality rather than copying this byte. | 0 |
| 89 | 5 | 4 | Includes byte 90, bit 0. Preview `0x950F00` reads and restores it; physique copy `0x953E10` and comparison `0x905400` handle the same four-bit mask. These operations do not establish its meaning. | 1-8 |
| 111 | 3 | 2 | No field-specific semantic use identified; preserved by complete-record copies. | 0 |
| 111 | 6 | 2 | No field-specific semantic use identified; preserved by complete-record copies. | 0 |
| 113 | 6 | 13 | Preserved by the 36-byte appearance copy in runtime construction `0x4DD240`. No semantic reader/setter identified. | 3,087 in record 0; 0 in all other 4,895 records |

These findings are a bounded static-code audit, not proof that an unidentified operation never exists: indirect or computed accesses can obscure a field. The complete layout splits otherwise-unassigned ranges at byte boundaries; adjacent Unknown rows do not necessarily represent separate logical fields. Each CSV value is normalized to start at bit 0, like the other packed codes. Byte 90, bit 0, remains explicitly included.

## `pd_data_license.bin`

AFS index: **25** in `0_text.afs`; resource ID: **`0x10019`**. This resource supplies player name, name-on-strip and commentary-ID variants. It is loaded directly as raw data, without the PES chunk header or compressed child tables.

### File layout

All offsets in this table are relative to the start of the file. `count` is the entry count stored at byte 8.

| Byte offset | Size | Type | Meaning |
| ---: | ---: | --- | --- |
| 0 | 8 | ASCII | Signature: `WEPLDATA` |
| 8 | 2 | u16 | Entry count |
| 10 | 2 | u16 | Unknown; zero in the supplied file |
| 12 | `2 * count` | u16[count] | Player-ID list |
| `12 + 2 * count` | `128 * count` | 128-byte entries | Name and commentary variants, in the same order as the ID list |

For a player ID found at list index `i`, its entry begins at:

`entry_offset = 12 + 2 * count + 128 * i`

The player ID is stored in the separate ID list, rather than inside the 128-byte entry. The supplied file has **207 entries**, with the entry array beginning at byte **426**, and a total size of **26,922 bytes**: `12 + 2 * 207 + 128 * 207`.

### Name and commentary entry

Entry size: **128 bytes**. Offsets below are relative to the start of the entry.

| Byte offset | Size | Type | Meaning |
| ---: | ---: | --- | --- |
| 0 | 46 | UTF-16LE string slot | First player-name variant |
| 46 | 46 | UTF-16LE string slot | Second player-name variant |
| 92 | 16 | Byte string slot | First name-on-strip variant |
| 108 | 16 | Byte string slot | Second name-on-strip variant |
| 124 | 2 | u16 | First commentary-name ID |
| 126 | 2 | u16 | Second commentary-name ID |

The first and second variants are also described as primary and alternate. These labels identify their stored order; they do not establish which variant is displayed in every game context.

For example, player ID **1022** is at ID-list index **191**. Its name variants are **Pinilla** and **Pirida**, and its strip-name variants are `P I N I L L A` and `P I R I D A`. Its name strings in `players_db.bin` child 0 are blank, so the separate resource is necessary to resolve the name.

### Variant selection and fallback

The selector is byte **51 of the 124-byte player record**, not an offset in this resource. Getter context and the selector choose between the first and second slots:

| Getter context | Selector at +51 equals 1 | Other selector values |
| ---: | --- | --- |
| 0 | Second slot | First slot |
| 3 | First slot | Second slot |
| Other nonzero contexts | Second slot | Second slot |

The precise meaning of selector codes 0 and 2 beyond this shared branch behavior is unresolved. The main player-name getter also treats an empty first UTF-16 code unit in the player record as a request to use the license-data fallback. Commentary ID `0xFFFF` similarly requests fallback; the fallback may finally choose a language-specific default.

The resource is loaded by `0x4DBC00`, with callback `0x4DBB90`. Name, strip-name and commentary accessors at `0x4DB970`, `0x4DBA20` and `0x4DBAD0` select the variants. This lookup does not replace the strings stored in player-record CSV exports.

## `boots.bin`

Child 0 contains an 828-byte table. The table is copied to decoded option-file offset **656,872**. Its individual element meanings are unresolved. It lies outside the main player block's inner encryption range but remains covered by the whole-file PC XOR layer.

## `uni_db.bin`

| Child | Size | Layout |
| ---: | ---: | --- |
| 0 | 22,528 | 64 x 352-byte national uniform bundles |
| 1 | 75,072 | 138 x 544-byte club uniform bundles |
| 2 | 0 | Empty table |
| 3 | 5,632 | 16 x 352-byte bundles; team mapping unresolved |
| 4 | 496 | 2 x 248-byte special bundles for team IDs 219 and 220 |

### Uniform bundle

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 248 | Four 62-byte strip records |
| 248 | 4 | Unknown metadata |
| 252 | 4 | Unknown metadata |
| 256 | 96 | Four 24-byte logo-setting records |
| 352 | 192 | Club only: four unknown 48-byte records |

National bundles end at offset 352. Club bundles end at offset 544. Special bundles contain only the four strip records and end at offset 248.

Strip variant order is: 0 first goalkeeper strip, 1 first outfield strip, 2 second goalkeeper strip, 3 second outfield strip. Runtime selection uses `role + 2 * alternate`, where role 0 is goalkeeper and role 1 is outfield.

### Strip record

Record size: **62 bytes**.

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u16[5] | Shirt colors, stored order 0-4 |
| 10 | u16[4] | Shorts colors |
| 18 | u16[3] | Socks colors |
| 24 | u16[3] | Captain colors |
| 30 | u16 | Name border color |
| 32 | u16 | Name fill color |
| 34 | u16 | Number border color |
| 36 | u16 | Number fill color |
| 38 | u16 | Shorts-number border color |
| 40 | u16 | Shorts-number fill color |
| 42 | u8 | Collar/variant |
| 43 | u8[4] | Shirt layer types 0-3 |
| 47 | u8 | Shorts type |
| 48 | u8 | Socks type |
| 49 | u8 | Captain type |
| 50 | u8 | Name location |
| 51 | u8 | Name type |
| 52 | u8 | Name shape |
| 53 | u8 | Number type |
| 54 | u8 | Shorts-number location |
| 55 | u8 | Logo location |
| 56 | u8 | Shorts-number flags |
| 57 | u8 | Rendering mode: 0 editable, nonzero prebuilt |
| 58 | u8 | Unknown flag; tested against 1 |
| 59 | u8 | Model-selector base |
| 60 | u8 | Editable flag |
| 61 | u8 | Unknown |

Color values are 16-bit codes; the channel ordering is unresolved here. The model-selector base may be adjusted through a lookup when constructing the runtime selector. The stored strip is distinct from the 100-byte runtime kit structure and its extended rendering structure.

### Logo settings

Record size: **24 bytes**.

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u8[2] | Unknown |
| 2 | u8 | Logo used: 0 no, 1 yes |
| 3 | u8 | Logo ID |
| 4 | u8[20] | Unknown |

An unused logo setting is represented by logo-used value 0 and logo ID 88. Editable logo images are stored separately in the option file as 80 records of 608 bytes.

## `formation.bin`

| Child | Size | Layout |
| ---: | ---: | --- |
| 0 | 1,260 | 210 x 6-byte set-piece/captain records |
| 1 | 12,726 | 202 x 63-byte compact formations |
| 2 | 7,560 | 210 x 36-byte auxiliary records |

### Set-piece and captain record

| Offset | Type | Field | Editable formation offset |
| ---: | --- | --- | ---: |
| 0 | u8 | Short free-kick taker slot | 111 |
| 1 | u8 | Long free-kick taker slot | 110 |
| 2 | u8 | Right corner taker slot | 109 |
| 3 | u8 | Left corner taker slot | 108 |
| 4 | u8 | Penalty taker slot | 112 |
| 5 | u8 | Captain slot | 113 |

These fields contain roster-slot selections, not player database IDs.

### Compact formation record

Record size: **63 bytes**.

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u8[10] | Outfield position codes, slots 1-10 |
| 10 | u8[10] | Outfield X coordinates, slots 1-10 |
| 20 | u8[10] | Outfield Y coordinates, slots 1-10 |
| 30 | u8[11] | First attack-direction ID, slots 0-10 |
| 41 | u8[11] | Second attack-direction ID, slots 0-10 |
| 52 | u8[11] | Defence-level codes, slots 0-10 |

Goalkeeper position 0 and coordinates X = 2, Y = 52 are supplied by accessors. They are not additional coordinate fields in the compact file.

### Auxiliary formation record

Record size: **36 bytes**.

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u8[12] | Unknown |
| 12 | u8[4] | Strategy assignments |
| 16 | u8[15] | Unknown |
| 31 | u8 | Back line |
| 32 | u8 | Zone press |
| 33 | u8 | Offside trap |
| 34 | u8 | Counter attack |
| 35 | u8 | Unknown |

The additional eight records in children 0 and 2 do not imply an ordinary 210-record expanded formation table. Ordinary editable formations contain 202 records.

## `empty_db_file.bin`

All three child tables decompress to zero bytes. Their slots remain part of the resource directory even though the tables are empty.

## PC option file

Filename: **`KONAMI-WIN32PES5OPT`**. Size: **1,250,304 bytes** (`0x131400`). Numbered saves such as `KONAMI-WIN32PES5000` are different save files and do not use this specification as a complete format description.

### Encoding

Two encoding layers apply:

1. A repeating 256-byte XOR key covers the entire PC file.
2. Nine block bodies use a word-based inner transform. The first block body is not inner-encrypted.

After removing the outer XOR, each encrypted little-endian word is decoded as:

```text
plain = ((stored - signed_key[word_index % 367]) mod 2^32) XOR 0x6C371625
```

The signed additive key is 367 bytes. The accompanying decoding constants store the equivalent editor representation; subtracting its value and adding 5,669 gives the same result. The word index restarts for each block. Option-file bodies are not zlib streams.

### Block header

Each body is preceded by a 12-byte header.

| Header offset | Type | Field |
| ---: | --- | --- |
| 0 | u32 | Declared body size |
| 4 | u32 | Sum of the inner-encrypted u32 words, modulo 2^32 |
| 8 | u8 | Zero in the header-building routine |
| 9 | u8 | Table-derived metadata byte |
| 10 | u8 | Save-type byte |
| 11 | u8 | Unknown |

The checksum is calculated after inner encryption and before the outer XOR. Only complete 32-bit words are transformed and summed. A declared body size may therefore be two bytes larger than its processed word range.

| Block | Body offset | Declared size | Processed word bytes | Contents |
| ---: | ---: | ---: | ---: | --- |
| 0 | 12 | 4,948 | 4,948 | Save metadata; not inner-encrypted |
| 1 | 5,144 | 1,232 | 1,232 | Settings |
| 2 | 9,508 | 4,522 | 4,520 | Stadiums, leagues and related data |
| 3 | 14,044 | 22,816 | 22,816 | Created players |
| 4 | 36,872 | 620,000 | 620,000 | Main players |
| 5 | 657,712 | 145,882 | 145,880 | Shirt numbers, rosters and formations |
| 6 | 803,608 | 19,320 | 19,320 | Club records |
| 7 | 822,940 | 146,240 | 146,240 | Uniforms and editable logos |
| 8 | 969,192 | 259,364 | 259,364 | Flag/emblem graphics and metadata |
| 9 | 1,228,568 | 21,016 | 21,016 | Additional state; unresolved |

Data also exists in gaps between these ranges. For example, the boot table at offset 656,872 lies after the main player body and before the roster block header.

### Database regions

| Decoded file offset | Count | Record size | Region |
| ---: | ---: | ---: | --- |
| 9,508 | 35 | 61 | Stadium names, UTF-8 |
| 11,643 | 35 | 1 | Stadium name-edited flags |
| 11,678 | 28 | 84 | League records |
| 14,044 | 184 | 124 | Created players |
| 36,872 | 5,000 | 124 | Main players |
| 656,872 | 828 | 1 | Boot table bytes; element meaning unresolved |
| 657,712 | 1,702 | 1 | National roster shirt numbers |
| 659,414 | 4,640 | 1 | Club/other roster shirt numbers |
| 664,054 | 1,702 | 2 | National roster player IDs |
| 667,458 | 4,640 | 2 | Club/other roster player IDs |
| 676,738 | 202 | 628 | Editable formations |
| 803,608 | 138 | 140 | Club identity records |
| 822,940 | 64 | 352 | National uniform bundles |
| 845,468 | 138 | 544 | Club uniform bundles |
| 920,540 | 80 | 608 | Editable logos |
| 969,192 | - | - | Editable flag/emblem block |

The runtime aggregate base corresponds to decoded file offset 5,132. Runtime region offsets are relative to that base, not to file offset zero.

### Club identity record

Record size: **140 bytes**. Ordinary clubs use team IDs 64-201.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 49 | Null-terminated club name, UTF-8 |
| 49 | 24 | Secondary full-name storage; ordinary PC display use not identified |
| 73 | 4 | Abbreviation storage |
| 77 | 31 | Auxiliary name storage initialized from the abbreviation; semantic read not identified |
| 108 | 2 | Base team ID |
| 110 | 1 | Name-edited flag |
| 111 | 1 | Unknown; alignment candidate before the emblem reference |
| 112 | 4 | Primary emblem reference; the editor uses the low u16 |
| 116 | 4 | Secondary emblem reference; the editor uses the low u16 |
| 120 | 1 | Primary emblem-edited flag |
| 121 | 1 | Secondary emblem-edited flag |
| 122 | 1 | Flag background pattern, 0-11 |
| 123 | 1 | Unknown; alignment candidate before the background color |
| 124 | 4 | Primary background color: R, G, B, preserved fourth byte |
| 128 | 4 | Secondary background color: R, G, B, preserved fourth byte |
| 132 | 1 | Two packed palette indices |
| 133 | 1 | Stadium ID |
| 134 | 1 | Palette-indices edited flag |
| 135 | 1 | Stadium-edited flag |
| 136 | 4 | Unresolved trailing storage; not required by 4-byte alignment |

The palette indices are `value & 15` and `value >> 4`. They are separate from the RGB background colors at offsets 124 and 128.

Name selection checks the name-edited flag and the caller's default-name selection. Other properties have their own override behavior. There is no universal rule that every option-file byte overrides every archive value.

#### Secondary name storage

The primary PC display fields are the full name at offset 0 and abbreviation at offset 73. `GetTeamName` at `0x8EFF50` selects only those two stored strings. The edited-name check at `0x8F0540` also compares only those fields with their defaults.

Default construction at `0x8ED800` additionally writes the default full name to the 24-byte field at offset 49 and the default abbreviation to the 31-byte field at offset 77. These fields are separate storage, not extensions of the preceding strings.

The general setter at `0x8F0650` has four selectors:

| Selector | Destination | Copy size |
| ---: | ---: | ---: |
| 0 | 0 | 49 |
| 1 | 49 | 24 |
| 2 | 73 | 4 |
| 3 | 77 | 31 |

The direct PC callers go through `0x8F08D0`, which selects only 0 or 2. Consequently, the normal name-edit path changes the primary fields without keeping the secondary fields in sync. The reset/default-name path obtains defaults through the ordinary getter rather than reading the secondary storage. No active caller of selectors 1 or 3, or a semantic read of the current PC field at offset 77, has been identified in the inspected paths. These fields should not be labeled as phonetic, translated or localized names without additional evidence.

The match-team snapshot builder at `0x44F4B0` also preserves four string regions with sizes 49, 24, 4 and 31. Its source selectors are 0, 0, 1 and 1: both full-name buffers come from the normal full name, and both abbreviation buffers come from the normal abbreviation. Copying a secondary region into a save snapshot does not establish a separate display purpose.

#### Previous-version name import

The legacy importer at `0x448E50` has a concrete read of a source record's offset 49. For source format 3 it imports that string as the full club name, while source formats 1 and 2 use offset 0. All three use the source abbreviation at offset 73. Source format 3 selects the directory `BESLES-52760PES4OPT` in `0x449500`, identifying this as a **PES 4 source layout**.

The imported full name is written to offset 0 of the destination PES 5 club record through `0x45A410` and `0x45A3A0`. This source-layout compatibility read is not evidence that the normal PES 5 display reads its own secondary name at offset 49.

#### Unresolved bytes at offsets 111, 123 and 136

Default construction clears the complete 140-byte record before filling its fields. Offsets 111, 123 and 136-139 receive no separate assignment in that constructor. They are zero in the available 138-club option-file table. No field-specific semantic reads or writes were identified for these locations in the inspected PC initialization, access, editing, import, snapshot and save paths.

Offsets 111 and 123 occupy single-byte gaps immediately before 4-byte fields at offsets 112 and 124. They are therefore **alignment candidates**, but this remains a layout inference. Offset 136 begins four trailing bytes after the preceding field ends at offset 135. Since offset 136 is already 4-byte aligned, those trailing bytes are **not explained by ordinary 4-byte end alignment**.

The bytes are still serialized: save routines `0x4356E0` and `0x435B20` transfer the whole 19,320-byte club table. The club restore routine at `0x95A8B0` copies a complete record and then preserves the 20-byte range at offsets 112-131, which includes offset 123. These are bulk preservation operations, not evidence of a separate field meaning. All six unresolved bytes must be retained when editing or rebuilding a record.

### Editable formation record

Decoded option-file offset: **676,738**. Count: **202 records**. Record size: **628 bytes**.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 2 | Team ID |
| 2 | 4 | Abbreviation storage |
| 6 | 32 | Player order: roster-slot indices |
| 38 | 64 | Unknown |
| 102 | 4 | Four strategy assignments |
| 106 | 1 | Overlapping centre-back slot |
| 107 | 1 | Strategy mode: 0 manual, 1 semi-auto |
| 108 | 1 | Left corner taker slot |
| 109 | 1 | Right corner taker slot |
| 110 | 1 | Long free-kick taker slot |
| 111 | 1 | Short free-kick taker slot |
| 112 | 1 | Penalty taker slot |
| 113 | 1 | Captain slot |
| 114 | 171 | Configuration 0 |
| 285 | 171 | Configuration 1 |
| 456 | 171 | Configuration 2 |
| 627 | 1 | Unknown |

The three configurations are initialized from the compact formation. The six-byte set-piece record and auxiliary strategy/tactic fields supply the corresponding expanded fields. Set-piece slots are not player IDs.

### Formation configuration

Record size: **171 bytes**. Offsets below are relative to the configuration start.

| Offset | Type | Field |
| ---: | --- | --- |
| 0 | u8 | Unknown; initialized to 1 |
| 1 | u8[10] | Outfield X coordinates, slots 1-10 |
| 11 | u8[10] | Outfield Y coordinates, slots 1-10 |
| 21 | u8[11] | Formation-position codes, slots 0-10 |
| 32 | u8[11][9] | Attack-direction flags, nine bytes per slot |
| 131 | u8[11] | Defence-level codes |
| 142 | u8[11] | Unknown; initialized to 1 |
| 153 | u8[11] | Unknown; initialized to 255 |
| 164 | u8 | Defence system |
| 165 | u8 | Sweeper slot |
| 166 | u8 | Attack/defence setting |
| 167 | u8 | Back line |
| 168 | u8 | Zone press |
| 169 | u8 | Offside trap |
| 170 | u8 | Counter attack |

For each slot, attack-direction byte 0 is unused by the default builder. Bytes 1-8 correspond to left, upper-left, up, upper-right, right, lower-right, down and lower-left. Each compact direction ID is expanded into a flag at that index. The goalkeeper coordinate pair is supplied as a fixed default and is not stored in the outfield coordinate arrays.

### Formation codes

| Field | Values |
| --- | --- |
| Defence system | 0 normal; 1 sweeper; 2 line |
| Attack/defence | 0 manual; 1 auto-defence; 2 normal; 3 auto-attack |
| Back line, zone press, offside trap, counter attack | 0 A; 1 B; 2 C |
| Strategy mode | 0 manual; 1 semi-auto |

| Strategy code | Meaning |
| ---: | --- |
| 0 | No strategy |
| 1 | Normal |
| 2 | Centre attack |
| 3 | Right-side attack |
| 4 | Left-side attack |
| 5 | Opposite-side attack |
| 6 | Change sides |
| 7 | Centre-back overlap |
| 8 | Zone press |
| 9 | Counter attack |
| 10 | Offside trap |
| 11 | Formation A |
| 12 | Formation B |

| Formation-position code | Meaning |
| --- | --- |
| 0 | GK |
| 1-3, 6-7 | CBT |
| 4 | CWP |
| 5 | ASW |
| 8, 9 | LB, RB |
| 10-14 | DM |
| 15, 16 | LWB, RWB |
| 17-21 | CM |
| 22, 23 | LM, RM |
| 24-28 | AM |
| 29, 30 | LW, RW |
| 31-35 | SS |
| 36-40 | CF |

The labels group several numerical position variants. They do not establish that those variants are interchangeable.

### League record

Record size: **84 bytes**. Count: **28 records**.

| Offset | Size | Field |
| ---: | ---: | --- |
| 0 | 21 | Unknown |
| 21 | 61 | Name, UTF-8 |
| 82 | 1 | Unknown |
| 83 | 1 | Name-edited flag |

Stadium names use a separate 35 x 61-byte UTF-8 table, followed by 35 individual name-edited flags. They are not serialized as 35 interleaved name/flag records.
