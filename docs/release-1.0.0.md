# AI Note Agent 1.0.0

## Identity

- Plugin ID: `ai-note-agent`
- Display name: `AI Note Agent`
- Version and GitHub tag: `1.0.0`
- Repository: https://github.com/open-center/ai-note-agent
- This is a new listing that replaces the old `notewright` entry; it does not change the old entry's identifier or overwrite any of its releases.

## Submission status

The initial [GitHub release](https://github.com/open-center/ai-note-agent/releases/tag/1.0.0) is public. The community directory submission form is prepared and awaiting the owner's explicit agreement to the developer policies and ongoing-maintenance commitment. Archive the old directory entry after the new plugin is installable. Existing users reinstall and copy their backed-up `data.json` as explained in README.

## Validation

The source uses the previously validated `ai-note-agent` ID and secret-prefix change. It was smoke-tested in a disposable vault on Obsidian 1.15.0: fresh load, new command IDs, legacy settings transfer, existing secret access, plaintext-key migration, reload, and the settings UI passed. All credentials in that test were synthetic and cleared afterward.

The reset version metadata, production build (`npm run build`), and lint (`npm run lint`) passed locally and in GitHub Actions. The [release workflow](https://github.com/open-center/ai-note-agent/actions/runs/41955335444) succeeded. The SHA-256 digests of all three published assets (`main.js`, `manifest.json`, and `styles.css`) exactly match the locally validated artifacts; the release manifest is `ai-note-agent` / `1.0.0`. The directory's automated review and new-ID community-browser installation must pass before archiving the old listing.

## Release notes

Initial release of the new `ai-note-agent` plugin entry. Includes the existing AI chat, note-editing tools, attachments, permission modes, concurrent conversations, and provider settings. Existing `notewright` users need to reinstall and transfer their settings as described in README. Existing secret references are preserved; newly stored keys use `ai-note-agent-`.
