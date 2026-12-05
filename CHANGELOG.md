# Changelog

## 1.2.0

- **Compatibility with Rite Consolidation:** a Synod called by the AI no longer changes a protected rite. Before, the AI Head of Rite of a protected rite could attend, and the Synod swapped one of the rite's tenets or doctrines back toward the main rite (for example, Criminal male adultery became Shunned). Now that Head of Rite stays away from Synods the AI calls, and Rite Consolidation counts it as a refusal: the Head of Faith who called it loses 25 opinion of your Head of Rite, which fades over about 5 years. Synods called by a player's theological puppet count as AI Synods. Synods called by a player, and a player Head of Rite's own answer, work as in Rite Consolidation.
- Works in any load order: the override (`rcon_synod_attends_trigger`, a copy of the trigger from Rite Consolidation 1.1.3) is in its own file, which sorts after Rite Consolidation's. Without Rite Consolidation nothing changes.
- Changes already made to a rite are not undone. If you are its Head of Rite, you can edit it again to restore them.

## 1.1.3

- Updated for CK3 1.21 (*Silk & Silver*). No gameplay changes: the vanilla triggers, effects, rule and Ecumenical Council event this mod copies were checked against 1.21 and are unchanged apart from the mod's own changes.

## 1.1.2

- **Fixed:** an Ecumenical Council called by a player's theological puppet (for example, a Pope who is your puppet) could still change a protected mainline rite, such as making another tenet core in place of one you chose. The mod treated those councils as the player's own, but the puppet chooses its proposals by itself. They now count as AI councils: a proposal to make a tenet core or to change a doctrine fails at the vote, even with a majority. Councils you call work as in vanilla.
- Changes already made to a rite are not undone; you can edit your rite again to restore them.

## 1.1.1

- **Fixed:** without Head of Faith Council Veto loaded, `error.log` reported "Variable 'hfcv_mod_loaded' is used but is never set" every time the game loaded. The warning was harmless and nothing else changes.

## 1.1.0

- An AI Head of Faith can no longer change a protected rite:
  - A newly elected AI Pope no longer swaps a core tenet of a protected rite.
  - An AI Head of Faith can no longer use Reaffirm Doctrine on a protected rite.
  - An AI Head of Faith no longer proclaims Armed Pilgrimages (or Struggle and Submission) a core tenet of a protected mainline rite.
- Ecumenical Councils called by the AI can no longer change a protected mainline rite: a proposal to make a tenet core or to change a doctrine fails at the vote, even with a majority, and the result explains why. Councils called by a player work as in vanilla.
- New game rule **PRR: Prohibit Protected Tenets**: Allowed (vanilla, default) or Blocked, for the AI prohibiting a tenet that is a core tenet of a protected rite.
- Not compatible with Head of Faith Council Veto, which overrides the same vote tally event. The game now tells you once per game if both mods are loaded (with Head of Faith Council Veto 1.1.1 or later).
- Changes already made to a rite are not undone.

## 1.0.1

- Fixed: an AI Head of Rite could still change a protected rite through the yearly Head of Rite drift added in By God Alone, which swaps a rite's tenets or doctrines on its own and does not use the rite editor. The drift now skips protected rites.
- Heresy outbreaks no longer pick a protected rite to diverge; they pick another rite of the faith instead.
- Changes already made to a rite are not undone.

## 1.0.0

- First release.
- An AI Head of Rite cannot edit a protected rite: a rite a player follows that is not one of the game's own rites.
- Rites founded by a player, or by a player's theological puppet, are marked as protected when founded.
- New game rule **PRR: Protect Mainline Rites**: Protected (default) or Not Protected (vanilla), for protected rites that become the mainline rite.
- Players get a message if a protected rite changes without a player edit while its Head of Rite is AI.
- English and Spanish localization; other languages fall back to English.
