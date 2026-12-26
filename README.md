# git-filter-repo-blood: a git-filter-repo alternative in Blood for rewriting git history

git-filter-repo-blood is a smaller version of [git-filter-repo](https://github.com/newren/git-filter-repo) written in [Blood](https://github.com/anomalyco/blood) that rewrites git repository history to keep, drop, move, or edit files across commits. It is for developers who want common filtering, blob stripping, text replacement, mailmap, and repository analysis with matching commit ids for its supported options. Blood is pre-alpha and so is this program, so work on a fresh clone and keep the original.

> **Not a full copy yet.** This first version does part of what git-filter-repo does. The goal is an exact copy, and the missing parts
> are listed below.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

You need Blood 0.0.23 and git 2.28 or newer.

```sh
blood build -o git-filter-repo-blood
blood test
```

## Use

Run it inside a fresh clone (`git clone --no-local` if the source is a local folder).

```sh
git-filter-repo-blood --analyze                                # what takes up space?
git-filter-repo-blood --path src --path README.md              # keep only these
git-filter-repo-blood --path secrets --invert-paths            # drop this
git-filter-repo-blood --subdirectory-filter lib                # make lib/ the root
git-filter-repo-blood --to-subdirectory-filter lib             # move everything into lib/
git-filter-repo-blood --path-glob '*.c' --path-rename old/:new/
git-filter-repo-blood --strip-blobs-bigger-than 10M
git-filter-repo-blood --replace-text rules.txt                 # lines such as  secret==>public
git-filter-repo-blood --mailmap people.txt
```

Add `--dry-run` to change nothing and only save the streams from before and after. `--help` lists all options.

Outside a fresh clone it refuses to run unless you pass `--force`. A normal run deletes the old history and removes the `origin` remote. Commits that become empty are dropped. `.git/filter-repo/` then says which commit and ref became what.

## Missing

- Python callbacks and use as a library
- `--sensitive-data-removal` and Git LFS reports
- `--state-branch`, `--stdin`, `--source`, `--target`, `--debug`
- shortened option names, such as `--strip-blobs-big`
- repositories with SHA-256 object names (the original has no support either)
- the check for refs that differ only in Unicode normalization, which matters on macOS

## Different

- With `--replace-text` and `--strip-blobs-bigger-than` together, the original can leave a big file in a merge that it simplifies. Here the file is dropped, so commit ids differ in that case.
- `--analyze --force` overwrites the reports in the folder. The original deletes the folder first.
- Regular expressions use Blood's `regex` package, not Python's `re`. Rare syntax may differ.
- Some messages are worded differently.

## Compared with the original

Compared with git-filter-repo at commit 7d9720d on Python 3.15.2, on generated repositories with merges, tags, renames and unusual file names. Refs, all objects and the reports matched for every option above, except in the first case under "Different". Dry-run streams and `--analyze` reports matched byte for byte.

Times are for 8,000 commits and 3,000 files (16 MB) on a busy Mac, so they are approximate. They are medians of 2 to 5 runs and include git's own work.

| | original | this |
| --- | --- | --- |
| start-up (`--version`) | 0.10 s | under 0.01 s |
| `--path src --no-gc` | 1.42 s | 0.95 s |
| `--path src`, with repacking | 2.49 s | 1.40 s |
| `--path docs --invert-paths --no-gc` | 1.70 s | 1.03 s |
| `--replace-text --no-gc` | 5.72 s | 1.92 s |
| `--analyze` | 1.16 s | 0.89 s |
| memory of the program itself, `--path` | 46 MB | 7 MB |
| memory of the program itself, `--replace-text` | 50 MB | 11 MB |
| memory of the program itself, `--analyze` | 52 MB | 26 MB |

The biggest process in either case is git, at 80 to 90 MB.

## Credit and licence

Translated from git-filter-repo by Elijah Newren and contributors, which is under the MIT licence. This program is under the same licence; see `LICENSE`. It is not part of that project or endorsed by it.

## Questions

### Can git-filter-repo-blood replace git-filter-repo?

Not completely, because both Blood and this first version are pre-alpha and it only implements part of git-filter-repo. It lacks Python callbacks, library usage, --sensitive-data-removal, Git LFS reports, --state-branch, --stdin, --source, --target, --debug, shortened option names, and macOS Unicode ref-normalization checks. It is an independent MIT-licensed translation not endorsed by git-filter-repo, so work on a fresh clone.

### Does git-filter-repo-blood produce the same commit ids as git-filter-repo?

In tests by this project against git-filter-repo commit 7d9720d, refs, objects, dry-run streams, and --analyze reports matched for every supported option except when --replace-text and --strip-blobs-bigger-than are combined on a simplified merge. Regular expressions also use Blood's regex package rather than Python's re, so rare patterns can behave differently.

### How fast is git-filter-repo-blood compared to git-filter-repo?

In approximate benchmarks measured by this project on a busy Mac with 8,000 commits and 3,000 files (16 MB), --replace-text --no-gc took 1.92 s versus 5.72 s and --path src with repacking took 1.40 s versus 2.49 s. The filter process itself used 7 MB for --path, 11 MB for --replace-text, and 26 MB for --analyze compared to 46 MB, 50 MB, and 52 MB for git-filter-repo, while git itself remained the largest process at 80 to 90 MB.
