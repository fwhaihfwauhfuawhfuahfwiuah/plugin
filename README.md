# FakeFriends

A [Vencord](https://github.com/Vendicated/Vencord) plugin that spoofs your client's local friend list to show extra "added" accounts — nickname, friend-list entry, and profile-popout friend status — without an actual friend request being sent or accepted.

**Important:** this only changes what *your own client* displays. It doesn't send friend requests, doesn't notify anyone, and doesn't change anything on Discord's servers or in anyone else's client. Info gated by Discord's actual privacy settings (bio, connections, etc. on non-mutual accounts) can't be spoofed this way — see the note in the code.

## Installation

```bash
cd Vencord/src/userplugins
git clone https://github.com/YOUR_USERNAME/FakeFriends-plugin.git FakeFriends
cd ../../..
pnpm build
```

Then restart Discord and enable **FakeFriends** under Vencord's plugin settings.

> If you haven't set up a `userplugins` folder yet, create it first: `mkdir -p Vencord/src/userplugins`

## Settings

- **Allowed Account Ids** — comma-separated Discord user ID(s) *of your own accounts* this should apply to. Leave blank to apply on every account you use.
- **Fake Friends Data** — JSON array of accounts to spoof as friends:
  ```json
  [{"id":"SOME_VALID_DISCORD_USER_ID","nickname":"YourNickname"}]
  ```
  - `id` must be a real, valid Discord user ID (needed to fetch their profile/avatar).
  - `nickname` is optional.
  - Online/idle/dnd/invisible status is always their **real** presence — not spoofable here by design.

## Notes on Discord internals

Discord's internal store method names shift between client versions. This plugin patches defensively (`patch()` helper) and logs to console on start:

```
[FakeFriends] Patched methods: [...]
```

If something stops working after a Discord update, check the console for `not found on store, skipping` warnings — that tells you which method got renamed, and you can adjust the corresponding `patch(...)` call in `index.ts`.

## License

MIT (or whatever you prefer — add a LICENSE file if you want this public).
