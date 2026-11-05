# AI Note Agent 1.0.0

## Identity

- Plugin ID: `ai-note-agent`
- Display name: `AI Note Agent`
- Version and GitHub tag: `1.0.0`
- Repository: https://github.com/open-center/ai-note-agent
- This is a new listing that replaces the old `notewright` entry; it does not change the old entry's identifier or overwrite any of its releases.

## Submission status

Published on November 5, 2026:

- [GitHub release 1.0.0](https://github.com/open-center/ai-note-agent/releases/tag/1.0.0) is public with all three verified assets.
- [Community listing](https://community.obsidian.md/plugins/ai-note-agent) is public. The automated review for release commit `df187d827cee2c8076852fe5c8d54bbd31f20726` completed; the public scorecard shows **Health Excellent / Review Satisfactory**, and **Add to Obsidian** is available.
- Release attestations, network checks, dependency checks, and byte-for-byte build reproduction passed. The scanner reports existing non-blocking TypeScript unsafe-value warnings in `src/system.ts`, plus recommendations for vault enumeration and clipboard access. These do not block this release.
- The old `notewright` listing was renamed **AI Note Agent Legacy** to release the display name, then archived. Its public 1.2.2 release remains intact. The previous administrator ID-change request was withdrawn and closed by the owner; the old rename PR is closed and the 1.2.3 draft is marked superseded.

### Client catalog propagation

At the final check during publication, the new entry was not yet in the GitHub mirror used by the in-app catalog, so community-browser installation could not be verified. The [official mirror workflow](https://github.com/obsidianmd/obsidian-releases/blob/master/.github/workflows/mirror-community-json.yml) is scheduled hourly at minute 17 (GitHub Actions can delay scheduled runs). The next scheduled run after publication is November 5, 2026, 11:17 Asia/Shanghai. This is a schedule, not a guaranteed availability time. The GitHub release is available for manual installation in the meantime. Do not claim an in-app install passed until the mirror includes `ai-note-agent` and a fresh installation has been checked.

Existing users reinstall and copy their backed-up `data.json` as explained in README.

## Validation

The source uses the previously validated `ai-note-agent` ID and secret-prefix change. It was smoke-tested in a disposable vault on Obsidian 1.15.0: fresh load, new command IDs, legacy settings transfer, existing secret access, plaintext-key migration, reload, and the settings UI passed. All credentials in that test were synthetic and cleared afterward.

The reset version metadata, production build (`npm run build`), and lint (`npm run lint`) passed locally and in GitHub Actions. The [release workflow](https://github.com/open-center/ai-note-agent/actions/runs/41955335444) succeeded. The SHA-256 digests of all three published assets (`main.js`, `manifest.json`, and `styles.css`) exactly match the locally validated artifacts; the release manifest is `ai-note-agent` / `1.0.0`. The directory review completed successfully. Community-browser installation remains unverified while the official client catalog mirror catches up; the temporary test vault and original user vault were left with no real-data migration performed.

## Release notes

Initial release of the new `ai-note-agent` plugin entry. Includes the existing AI chat, note-editing tools, attachments, permission modes, concurrent conversations, and provider settings. Existing `notewright` users need to reinstall and transfer their settings as described in README. Existing secret references are preserved; newly stored keys use `ai-note-agent-`.
