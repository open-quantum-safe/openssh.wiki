
1. Navigate to the [Github Releases Page](https://github.com/open-quantum-safe/openssh/releases/new).
1. Select the tag name for this release using this format: `OQS-OpenSSH-snapshot-yyyy-mm`. e.g. `OQS-OpenSSH-snapshot-2024-08`
1. Enter the tag under "Choose a tag" and select "Create a new Tag". n.b. We are not actually creating a tag right now, just generating release notes for the repository.
1. Click "Generate release notes".
1. Copy the text into [RELEASE.md](https://github.com/open-quantum-safe/openssh/blob/OQS-v9/RELEASE.md).
1. Update the rest of `RELEASE.md` as appropriate. e.g. liboqs version, dates, etc.
1. Update the macros in [version.h](https://github.com/open-quantum-safe/openssh/blob/OQS-v9/version.h).
1. Stage a commit, submit a PR, and merge the changes. e.g. PR #171
1. Repeat steps 1-4. Click "Publish Release"
