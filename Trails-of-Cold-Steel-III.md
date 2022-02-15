# Quick reference

Most tables can be found in the `data/text` subfolder relative to the installation path.
The `dat` subfolder contains tables for the japanese version, `dat_en` for english, and `dat_fr` for french.
The file names may not be completely identical between languages (e.g. `item_en` instead of `item`).

| file name    | header name | contents |
|--------------|-------------|----------|
| t_active.tbl | ActiveVoiceTableData | Parameters for active voices that pop up during exploration (chest messages, big monster, etc...) |
| t_assetcache.tbl | AssetCache |  |
| t_attach.tbl | AttachTableData |  |
| t_battle.tbl | BattleUIData |  |
| t_bgm.tbl | bgm |  |
| t_btlsys.tbl | AtBonus | AT Bonus pattern and likelihood |
| t_btlsys.tbl | BattleVoiceData_A |  |
| t_btlsys.tbl | BattleVoiceData_B |  |
| t_btlsys.tbl | BattleVoiceData_C |  |
| t_btlsys.tbl | BattleVoiceData_D |  |
| t_btlsys.tbl | BattleVoiceData_E |  |
| t_btlsys.tbl | BattleVoiceData_F |  |
| t_btlsys.tbl | BattleVoiceData_G |  |
| t_btlsys.tbl | BattleVoiceData_H |  |
| t_btlsys.tbl | BattleVoiceData_I |  |
| t_btlsys.tbl | MissionData |  |
| t_btlsys.tbl | MissionText |  |
| t_btlsys.tbl | #struct OverRisePoint |  |
| t_btlsys.tbl | TacticalBonus | Victory Bonuses (First Strike, Scouter, etc...) |
| t_chrdata.tbl | CharData |  |
| t_chrdata.tbl | CharVoiceData |  |
| t_chrdata.tbl | CheckEquipFlag |  |
| t_chrdata.tbl | KisinPartnerData |  |
| t_chrdata.tbl | KisinPilotData |  |
| t_evtable.tbl | EventTableData |  |
| t_face.tbl | CutinCharData |  |
| t_face.tbl | CutinCharDetailData |  |
| t_face.tbl | PopupMsgFaceCharData |  |
| t_fish.tbl | fish_chr |  |
| t_fish.tbl | fish_pnt |  |
| t_fish.tbl | fish_voice |  |
| t_fish.tbl | rod_base |  |
| t_fish.tbl | rod_lst |  |
| t_fish.tbl | rod_parts |  |
| t_fish.tbl | text_lst |  |
| t_footstep.tbl | FootStepData |  |
| t_hikitugi.tbl | hkitugi_lst | New Game+ Parameters |
| t_horse.tbl | HorseData |  |
| t_itemhelp.tbl | CompHelpData | Various descriptions for auto-generated descriptions (power rating, AoE size, …) |
| t_itemhelp.tbl | ItemHelpData | Effect descriptions for auto-generated descriptions |
| t_item.tbl | item_q | Quartzes |
| t_item.tbl | item | Weapons, accessories, food, books, ... |
| t_jump.tbl | MapJumpData |  |
| t_likelv.tbl | LikeChara |  |
| t_likelv.tbl | LikeLevelExp |  |
| t_linkab.tbl | LinkAbList |  |
| t_linkab.tbl | LinkAbRateA |  |
| t_linkab.tbl | LinkAbRateB |  |
| t_linkab.tbl | LinkAbText |  |
| t_linkab.tbl | LinkLevelExp |  |
| t_magic.tbl | btcalc |  |
| t_magic.tbl | magic | Arts, crafts, brave orders |
| t_magic.tbl | magicbo | Brave orders |
| t_mapbgm.tbl | MapBgmTableData |  |
| t_marker.tbl | MarkerTableData |  |
| t_mg07.tbl | MG07ChrData |  |
| t_mg07.tbl | MG07PlayerList |  |
| t_mg07.tbl | text_lst |  |
| t_mg08.tbl | MG08Card |  |
| t_mg08.tbl | MG08CharMsg |  |
| t_mg08.tbl | MG08EnemyAi |  |
| t_mg08.tbl | MG08PlyMsg |  |
| t_mg08.tbl | MG08PresetDeck |  |
| t_mg08.tbl | MG08Text |  |
| t_mg08.tbl | MG08Title |  |
| t_mons.tbl | char_revise | (no rows) |
| t_mons.tbl | status | Monster (enemy) stats |
| t_mstqrt.tbl | MasterQuartzBase | Determines which stat patterns each master quartz uses |
| t_mstqrt.tbl | MasterQuartzData | Master quartz effect strength and memo id |
| t_mstqrt.tbl | MasterQuartzDummy | Maps EX master quartzes to their original |
| t_mstqrt.tbl | MasterQuartzMemo | Master quartz effect descriptions |
| t_mstqrt.tbl | MasterQuartzStatus | Master quartz stat patterns |
| t_mstqrt.tbl | #struct MasterQuartzDummy2 | (no rows) |
| t_name.tbl | NameTableData |  |
| t_namevis.tbl | NameVis |  |
| t_naviicon.tbl | NaviIconTableData |  |
| t_navi.tbl | NaviTextData |  |
| t_navi.tbl | QSChapter |  |
| t_notebook.tbl | QSBook |  |
| t_notebook.tbl | QSChapter |  |
| t_notecard.tbl | QSCard |  |
| t_notecard.tbl | QSChapter |  |
| t_notechar.tbl | QSChapter |  |
| t_notechar.tbl | QSChar |  |
| t_notechar.tbl | TopPageData |  |
| t_notecook.tbl | QSCook |  |
| t_notecook.tbl | QSCoolVoice |  |
| t_notefish.tbl | QSFish |  |
| t_notehelp.tbl | QSChapter |  |
| t_notehelp.tbl | QSHelp |  |
| t_notemons.tbl | QSChapter | Monster notebook chapters |
| t_notemons.tbl | QSMons | Assigns monsters to a chapter |
| t_notesynp.tbl | QSBook |  |
| t_notesynp.tbl | QSBookScp |  |
| t_notesynp.tbl | QSChapter |  |
| t_orb.tbl | BaseList | Orbment line lengths and slot restrictions |
| t_orb.tbl | OrbLineList | Position of each slot on the ARCUS |
| t_partysele.tbl | PTBadTerm |  |
| t_place.tbl | PlaceTableData |  |
| t_qu_cost.tbl | QuartzCost | Sepith cost for quartz synthesis |
| t_quest.tbl | QSChapter |  |
| t_quest.tbl | QSPartResultAP |  |
| t_quest.tbl | QSRank |  |
| t_quest.tbl | QSText |  |
| t_quest.tbl | QSTitle |  |
| t_quest.tbl | QSTrophyCheck |  |
| t_quest.tbl | SchoolGrade |  |
| t_reverb.tbl | preset |  |
| t_se.tbl | se |  |
| t_shop.tbl | FPointItem |  |
| t_shop.tbl | ShopConv |  |
| t_shop.tbl | ShopGoods |  |
| t_shop.tbl | ShopItem |  |
| t_shop.tbl | ShopTitle |  |
| t_slot.tbl | SlotCost | Sepith costs for opening orbment slots |
| t_slot.tbl | SlotEp | Amount of EP increased by opening orbment slots |
| t_status.tbl | char_revise | Per-monster stat modifiers on harder difficulties |
| t_status.tbl | field_attack_data |  |
| t_status.tbl | game_difficulty | Base difficulty stat modifiers |
| t_status.tbl | status_p | Player character stats |
| t_status.tbl | status_revise | Per-stat modifier for harder difficulties |
| t_text.tbl | TextTableData |  |
| t_title.tbl | TitleData |  |
| t_trade.tbl | trade |  |
| t_vctiming.tbl | VoiceTiming |  |
| t_vctiming.tbl | VoiceTimingInfo |  |
| t_voice.tbl | voice |  |

# Flags

Flags are used in multiple places, such as the magic, item, and monster tables.
They are encoded as null-terminated ASCII strings.
Order doesn't seem to matter, but they are normally sorted.

| Flag | Description |
|------|-------------|
| 0 | Probably a placeholder for otherwise empty flag sets/strings. |
| A | ? |
| B | For magic/items this means they can be used in battle. For monsters, unknown effect. |
| C | Can be used out of battle. |
| D | Do not move, i.e. only allow targets that are in range. |
| E | Can target enemies. |
| F | (not used) |
| G | Monsters: Ailments and debuffs last at most one turn. |
| H | ? |
| I | Guarantee hit, ignoring AGL/evasion (but not shields or magic evasion). |
| J | ? |
| K | ? (only non-human bosses) |
| L | ? |
| M | ? |
| N | ? (normal attack only) |
| O | ? (Shadow Stitch only) |
| P | Can target party members. |
| Q | ? |
| R | Can target KO targets. |
| S | Monsters: Show higher element efficacy (notebook and combat stats). |
| T | ? |
| U | ? |
| V | ? |
| W | ? |
| X | ? |
| Y | ? |
| Z | Effect description (first line of craft/item/etc description) is only auto-generated when this flag is _not_ present. |


# Color codes

Some strings (e.g. item descriptions, carry over menu text, perhaps even all strings) allow changing the color using one of the following codes.
The table is not necessarily exhaustive, other colors may be possible.

| Code | Color | approximate HTML color code |
|------|-------|-----------------------------|
| `#0C` | white | `#ffffff` |
| `#1C` | green | `#55ff8d` |
| `#2C` | green | `#55ff8d` |
| `#3C` | red | `#ff8d8d` |
| `#4C` | red | `#ff8d8d` |
| `#5C` | red | `#ff8d8d` |
| `#6C` | blue | `#8dffff` |
| `#7C` | blue | `#8dffff` |
| `#8C` | very light blue | `#e2ffff` |
| `#9C` | yellow | `#ffff71` |
| `#10C` | white | `#ffffff` |
| `#11C` | orange | `#ffe271` |
| `#12C` | white | `#ffffff` |
| `#13C` | white | `#ffffff` |
| `#14C` | white | `#ffffff` |
| `#15C` | white | `#ffffff` |