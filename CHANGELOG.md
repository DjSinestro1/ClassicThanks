# 1.0.1

- Fixes the party/raid caster exclusion applying only to whispers. It now blocks every thank-you mode for your group members, including built-in emotes and custom-emote prompts; OctoWoW also excludes group casters from Say and automatic custom emotes.
- Renames the checkbox to Do not thank party/raid buff casters so its effect is clear.
- Preserves existing saved checkbox selections and continues allowing replies to outsiders when Allow thank-yous while grouped is enabled.
- Adds `/ct groupthanks on|off`; keeps `groupwhisper` as an alias for the same setting.

# 1.0.0

- Brings the options window and behavior up to Forever Thanks 0.1.0.23.
- Adds shared or character-specific custom whispers, caster/buff placeholders, and editable random whisper reply lists.
- Adds targeted Thank/random animated emotes plus optional custom-emote drafts (Prepare emote, then Enter).
- Adds a five-second default delay, per-caster cooldowns from 10 to 3600 seconds, group-whisper filters, and ignored buffs.
- Thanks only for buffs lasting strictly more than five minutes; ignores restored login/zoning buffs and short effects.
- Allows combat replies when client data is readable and chat is permitted; skips hidden/restricted data safely.
- Spaces replies from different casters instead of dropping the second, and waits briefly for random animations when moving.
- Adds the heart minimap button with click-to-toggle options, saved hide/show, square-map positioning, and Leatrix Plus icon-bag compatibility.
- Preserves existing settings and client-specific detection. Custom text emotes use normal chat confirmation; whispers and built-in emotes remain automatic.

# 0.1.0-beta.5

- Ports the Forever-tested targeted-emote fix: use the caster's plain character name for THANK, but preserve realm-qualified whisper addresses.
- Corrects false blocked warnings by interpreting PerformEmote's return as a restriction flag, matching Blizzard's chat UI.
- Never changes your target or requires targeting the buff caster. Whisper remains the default and saved emote choices persist.
- Automated regression tests cover names, delayed replies, and restriction flags. In-game verification on this client is still required.

# 0.1.0-beta.4

- Adds optional targeted THANK emotes via mode emote; automatic whispers remain the default.
- Saves the selected mode; mode whisper restores private replies. The channel command is an alias.
- Preserves duration filters, cooldowns, and 28 whisper replies. Mode changes cancel pending replies.
- No chat-text emotes, retargeting, automatic whisper fallback, or retries when an emote fails.
- Targeted delivery and Classic/Retail automatic emotes still need in-game testing.

# 0.1.0-beta.3

- Restored fully automatic private whispers; previous SAY settings migrate to WHISPER.
- Removed manual say drafts and the send command.
- Kept all 28 replies, duration filtering, and cooldowns.

# 0.1.0-beta.2

- Initial public Classic Era beta, targeting 1.15.9.
- 28 rotating replies, buffs strictly longer than two minutes, player-only caster detection.
- Say is the default; /ct channel whisper switches to automatic private thanks.
- Outdoors, /ct send opens the prepared say reply for the player to submit with Enter.
- Saved settings, cooldowns, local previews, and modern/legacy Classic API tests.
- Not yet tested end-to-end in-game; other Classic expansions are not validated.
