# HowTo: Setting up a Development Environment

The recommended way to develop LuCI is to edit it on a real OpenWrt system in conjunction with an editor or IDE which supports remotely editing files via the SCP or SFTP protocol.

There are various ways to run OpenWrt, it can be either installed on real hardware or deployed within a virtual machine. Using an OpenWrt x86 image in Qemu (or Qemu-KVM / Virt-Manager) is a good choice to develop LuCI. Refer to [OpenWrt on Qemu](https://openwrt.org/docs/guide-user/virtualization/qemu) for details.

## Required Software

Once the base OpenWrt system is up and running and SSH authentification is set up, make sure that LuCI is installed and accessible in the browser. If not present already, install it with `opkg update; opkg install luci`. Afterwards ensure that the web server is enabled and started with `/etc/init.d/uhttpd enable; /etc/init.d/uhttpd start`.

Proceed with installing the `openssh-sftp-server` package in order to make OpenWrts root filesystem available via SFTP. Point your IDE or editor to the IP address of the OpenWrt system, provide the root credentials and make sure you can access the filesystem contents.

## Filesystem paths

Most LuCI code resides in `/usr/lib/lua/luci` while web assets (JavaScript, CSS, etc.) are located in the `/www` directory on the target system. 

## Modifying code

All files can be usually edited directly on the system. Note that the LuCI framework caches precompiled variants of its Lua libraries in the `/tmp` directory, it is recommended to use `uci set luci.ccache.enable=0; uci commit luci` in order to disable the code caching for development purposes.

## Integrating changes

Once done, copy the files from the target system into your local git clone and commit them. Files from `/usr/lib/lua` belong into the `luasrc/` directories of the corresponding repository component, files from `/www` belong into `htdocs/` and anything else into the `root/` directory. Take a look at existing modules to get an idea of the general structure.

# Alternative: Full Buildroot & Multi-PR Workflow

While live-editing files via SFTP is ideal for rapid UI changes, building full firmware images from the OpenWrt buildroot is useful when:

* Testing LuCI changes alongside custom image configurations or packages.
* Maintaining multiple independent Pull Request (PR) branches simultaneously without constantly switching checkouts or losing build artifacts.
* Automatically rebasing open PR branches against `upstream` and cleaning them up once merged.

## Directory Layout & Remotes

This workflow keeps your LuCI Git clone—along with any standalone out-of-tree packages or upstream OpenWrt C repositories—as sibling directories alongside the OpenWrt buildroot. Feed repositories (`luci`, custom themes/apps) are linked into `openwrt/feeds.conf` via `src-link`, while local C-package clones (such as `netifd`, `procd`, or `ucode`) are automatically exported as `0990-local-build.patch` overlays before compilation:

```text
~/openwrt-dev/
|-- configs/
|   `-- my-router.diffconfig   # Saved via ./scripts/diffconfig.sh
|-- luci/                      # Your LuCI git clone (origin = fork, upstream = openwrt/luci)
|-- openwrt/                   # OpenWrt buildroot
|   `-- feeds.conf             # Points 'luci' (and optional custom feeds) via src-link
|-- lib.sh                     # Shared logging, branch detection, and interactive menu helpers
|-- sync                       # Pulls upstream, prunes merged PRs, and rebases open branches
|-- merge-branches             # Merges active feature branches into 'local-build'
|-- export-patches             # Exports local C-repo changes as 0990-local-build.patch files
`-- build                      # Runs merge-branches -> export-patches -> make
```

1. **Clone and configure the remotes inside `~/openwrt-dev/luci`:**

```bash
cd ~/openwrt-dev
git clone https://github.com/openwrt/luci
cd luci
git remote rename origin upstream
git remote add origin git@github.com:<your-username>/luci.git
git fetch --all
```

2. **Point `openwrt/feeds.conf` to your local `luci` clone via `src-link`:**

```bash
cd ~/openwrt-dev/openwrt
cp feeds.conf.default feeds.conf
sed -i "s|^src-git luci .*|src-link luci \$HOME/openwrt-dev/luci|" feeds.conf
# Optional: add standalone out-of-tree repositories (e.g., custom themes/apps)
# echo "src-link custom \$HOME/openwrt-dev/luci-theme-footstrap" >> feeds.conf
./scripts/feeds update -a
./scripts/feeds install -a
```

## Branch Strategy

1. **Keep `master` (or `main`) clean:** Never commit directly to the default branch; let scripts reset it to `upstream`.
2. **One branch per feature/PR:** Create a dedicated branch (e.g., `fix-firewall-typo`, `add-wireguard-status`) for each PR you submit.
3. **Ephemeral `local-build` branch:** Before compiling, the build script merges all of your active feature branches into a disposable `local-build` branch. If branch tips have not changed since the last run, it skips the merge to preserve file modification times (`mtime`) and avoid unnecessary rebuilds.

## Shared Helper Library (`lib.sh`)

All workflow scripts source `lib.sh` for consistent colored logging, `ERR` traps, default branch detection (`upstream/HEAD` -> `origin/HEAD` -> `main`/`master`), repository discovery in `~/openwrt-dev/`, and interactive menus (using `gum` or `fzf` when available, with a POSIX-style numbered fallback).

```bash
#!/usr/bin/env bash
# Shared variables and helpers for openwrt-dev scripts

DEV_DIR="${DEV_DIR:-$HOME/openwrt-dev}"
OPENWRT_DIR="${OPENWRT_DIR:-$DEV_DIR/openwrt}"
CONFIG_DIR="${CONFIG_DIR:-$DEV_DIR/configs}"

log()      { printf '\n\033[1;34m[%s] ==> %s\033[0m\n' "$(date +%H:%M:%S)" "$1"; }
log_sub()  { printf '  \033[0;36m->\033[0m %s\n' "$1"; }
log_warn() { printf '  \033[1;33m!\033[0m %s\n' "$1" >&2; }
log_err()  { printf '\n\033[1;31m[%s] ERROR: %s\033[0m\n' "$(date +%H:%M:%S)" "$1" >&2; }

enable_err_trap() {
	set -E
	trap 'log_err "Command failed (exit $?) at ${BASH_SOURCE[0]##*/}:${BASH_LINENO[0]}: ${BASH_COMMAND}"' ERR
}

# Interactive selector using gum, fzf, or numbered fallback; prints chosen item to stdout
select_menu() {
	local header="$1"
	shift
	local -a items=("$@")

	[ ${#items[@]} -gt 0 ] || return 1

	if [ ${#items[@]} -eq 1 ]; then
		printf '%s\n' "${items[0]}"
		return 0
	fi

	if [ -t 0 ] && [ -t 2 ] && command -v gum >/dev/null 2>&1; then
		printf '%s\n' "${items[@]}" | gum choose --header="$header" || exit 130
	elif [ -t 0 ] && [ -t 2 ] && command -v fzf >/dev/null 2>&1; then
		printf '%s\n' "${items[@]}" | fzf --height=~20 --reverse --prompt="$header> " || exit 130
	else
		echo "$header" >&2
		local i=1 item num
		for item in "${items[@]}"; do
			printf '  %2d) %s\n' "$i" "$item" >&2
			i=$((i + 1))
		done
		while true; do
			read -r -p "Enter number (or Ctrl+C to cancel): " num </dev/tty
			if [[ "$num" =~ ^[0-9]+$ ]] && [ "$num" -ge 1 ] && [ "$num" -le ${#items[@]} ]; then
				printf '%s\n' "${items[$((num - 1))]}"
				return 0
			fi
			log_warn "Invalid selection. Try again."
		done
	fi
}

# Print the default/upstream branch name (e.g. main or master) for a Git repo
get_base_branch() {
	local repo="$1"
	local base
	base=$(git -C "$repo" symbolic-ref --short refs/remotes/upstream/HEAD 2>/dev/null || true)
	base="${base#upstream/}"
	[ -n "$base" ] || base=$(git -C "$repo" symbolic-ref --short refs/remotes/origin/HEAD 2>/dev/null || true)
	base="${base#origin/}"
	if [ -z "$base" ]; then
		if git -C "$repo" show-ref --verify --quiet refs/heads/main; then
			base="main"
		else
			base="master"
		fi
	fi
	printf '%s\n' "$base"
}

# Print directory basenames of all Git repos / OpenWrt buildroots in $DEV_DIR (excluding configs)
list_dev_repos() {
	local d name
	for d in "$DEV_DIR"/*/; do
		[ -d "$d" ] || continue
		name="$(basename "${d%/}")"
		[ "$name" = "configs" ] && continue
		[ -e "$d/.git" ] || [ -x "$d/scripts/feeds" ] || continue
		printf '%s\n' "$name"
	done
}
```

## 1. Syncing & Rebasing PR Branches (`sync`)

Requires the GitHub CLI (`gh`) to automatically detect when an open PR has been merged upstream and offer to delete the stale branch.

```bash
#!/usr/bin/env bash
set -euo pipefail

# shellcheck source=lib.sh
source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/lib.sh"
enable_err_trap

usage() {
	cat <<EOF
Usage: ${0##*/} [-h] [all | REPO]

Synchronize repositories in \$DEV_DIR (default: ~/openwrt-dev): pull upstream
changes, prune merged GitHub PR branches via 'gh', and rebase open feature
branches onto the upstream base branch.

Arguments:
  all       Synchronize all repositories in \$DEV_DIR
  REPO      Synchronize a specific repository directory (interactive if omitted)

Options:
  -h, --help  Show this help message and exit

Environment:
  DEV_DIR     Workspace root containing repositories (default: ~/openwrt-dev)
EOF
}

case "${1:-}" in
	-h|--help) usage; exit 0 ;;
esac

select_dirs() {
	local -a candidates
	mapfile -t candidates < <(list_dev_repos)

	if [ ${#candidates[@]} -eq 0 ]; then
		log_err "No repositories found in $DEV_DIR"
		exit 1
	fi

	local choice="${1:-}"
	if [ -z "$choice" ]; then
		choice=$(select_menu "Select directory to synchronize:" "all" "${candidates[@]}")
	fi

	if [ "$choice" = "all" ]; then
		TARGETS=("${candidates[@]/#/$DEV_DIR/}")
	elif [ -d "$DEV_DIR/$choice" ] && [ "$choice" != "configs" ]; then
		TARGETS=("$DEV_DIR/$choice")
	else
		log_err "'$choice' is not a valid repository in $DEV_DIR"
		exit 1
	fi
}

get_gh_repo() {
	git -C "$1" remote get-url "$2" | sed -E \
		-e 's#^(git@github\.com:|https://github\.com/)##' \
		-e 's#\.git$##'
}

sync_and_rebase() {
	local repo="$1"

	command -v gh >/dev/null 2>&1 || { log_err "'gh' CLI is required"; exit 1; }
	gh auth status >/dev/null 2>&1 || { log_err "Run 'gh auth login' first"; exit 1; }

	if ! git -C "$repo" diff --quiet || ! git -C "$repo" diff --cached --quiet; then
		log_err "Uncommitted changes in $repo"
		exit 1
	fi

	local base upstream_repo fork_repo fork_owner
	base=$(get_base_branch "$repo")
	upstream_repo=$(get_gh_repo "$repo" upstream)
	fork_repo=$(get_gh_repo "$repo" origin)
	fork_owner="${fork_repo%%/*}"

	git -C "$repo" fetch upstream "$base"
	git -C "$repo" checkout -B "$base" "upstream/$base"
	git -C "$repo" remote prune origin

	mapfile -t branches < <(
		git -C "$repo" for-each-ref --format='%(refname:short)' refs/heads/ \
			| grep -vxE "(local-build|${base}|main|master)" || true
	)

	for branch in "${branches[@]}"; do
		local merged_pr
		merged_pr=$(gh pr list -R "$upstream_repo" --head "$branch" --state merged \
			--json number,headRepositoryOwner \
			--jq ".[] | select(.headRepositoryOwner.login == \"$fork_owner\") | .number" \
			2>/dev/null | head -n1 || true)

		if [ -n "$merged_pr" ]; then
			log_sub "PR #$merged_pr for '$branch' was merged into $upstream_repo"
			read -r -p "Delete branch '$branch' locally and on origin? [y/N] " reply </dev/tty
			if [[ $reply == [Yy] ]]; then
				git -C "$repo" branch -D "$branch"
				git -C "$repo" push origin --delete "$branch" 2>/dev/null || true
			else
				log_err "Aborted."
				exit 1
			fi
			continue
		fi

		log_sub "Rebasing '$branch' onto upstream/$base"
		git -C "$repo" rebase "upstream/$base" "$branch" \
			|| { git -C "$repo" rebase --abort; exit 1; }

		if git -C "$repo" ls-remote --exit-code --heads origin "$branch" >/dev/null 2>&1; then
			if [ "$(git -C "$repo" rev-parse "$branch")" != "$(git -C "$repo" rev-parse "origin/$branch")" ]; then
				git -C "$repo" push --force-with-lease origin "$branch"
			fi
		fi
	done

	git -C "$repo" checkout "$base"
}

TARGETS=()
select_dirs "${1:-}"

for target_dir in "${TARGETS[@]}"; do
	log "Synchronizing: $(basename "$target_dir")"

	if [ -x "$target_dir/scripts/feeds" ]; then
		log_sub "Updating OpenWrt buildroot and feeds"
		if [ "$(git -C "$target_dir" branch --show-current)" = "local-build" ]; then
			git -C "$target_dir" checkout -q "$(get_base_branch "$target_dir")"
		fi
		git -C "$target_dir" pull --ff-only
		if [ -e "$target_dir/feeds/luci/.git" ] && [ ! -L "$target_dir/feeds/luci" ]; then
			"$target_dir/scripts/feeds" update packages routing telephony video
			log_sub "Syncing nested LuCI feed and rebasing PR branches"
			sync_and_rebase "$target_dir/feeds/luci"
			"$target_dir/scripts/feeds" update -i luci
		else
			"$target_dir/scripts/feeds" update
		fi
		"$target_dir/scripts/feeds" install -a
	elif git -C "$target_dir" remote get-url upstream >/dev/null 2>&1; then
		log_sub "Syncing fork and rebasing PR branches"
		sync_and_rebase "$target_dir"
	else
		log_sub "Pulling latest changes"
		git -C "$target_dir" pull --ff-only
	fi
done
```

## 2. Merging Feature Branches (`merge-branches`)

Combines all active feature branches across every repository in `~/openwrt-dev/` into `local-build` (auto-committing remembered `git rerere` resolutions when overlapping PRs touch adjacent lines) and refreshes `openwrt/feeds/` indices only if a `src-link` feed changed.

```bash
#!/usr/bin/env bash
set -euo pipefail

# shellcheck source=lib.sh
source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/lib.sh"
enable_err_trap

FEEDS_CHANGED=()

usage() {
	cat <<EOF
Usage: ${0##*/} [-h]

Merge all active feature branches in each repository under \$DEV_DIR into an
ephemeral 'local-build' branch (skipping repositories whose branch tips have
not changed to preserve file mtimes) and refresh OpenWrt feed indices if any
src-link feed changed.

Options:
  -h, --help  Show this help message and exit

Environment:
  DEV_DIR       Workspace root containing repositories (default: ~/openwrt-dev)
  OPENWRT_DIR   Path to OpenWrt buildroot (default: $DEV_DIR/openwrt)
EOF
}

case "${1:-}" in
	-h|--help) usage; exit 0 ;;
esac

sync_local_build() {
	local name="$1"
	local repo="$2"

	[ -e "$repo/.git" ] || return 0
	git -C "$repo" rev-parse --verify HEAD >/dev/null 2>&1 || return 0

	local old_head base_branch
	old_head=$(git -C "$repo" rev-parse HEAD)
	base_branch=$(get_base_branch "$repo")

	mapfile -t feature_branches < <(
		git -C "$repo" for-each-ref --format='%(refname:short)' refs/heads/ \
			| grep -vxE "(local-build|${base_branch}|main|master)" || true
	)

	if [ ${#feature_branches[@]} -eq 0 ]; then
		if [ "$(git -C "$repo" branch --show-current)" = "local-build" ]; then
			log_sub "'$name': no feature branches left -> resetting to '$base_branch'"
			git -C "$repo" checkout -q "$base_branch"
			git -C "$repo" branch -D local-build >/dev/null 2>&1 || true
			git -C "$repo" config --local --unset-all branch.local-build.sync-state 2>/dev/null || true
		fi
	else
		local desired_state current_state
		desired_state="$(git -C "$repo" for-each-ref --format='%(refname:short)=%(objectname)' \
			"refs/heads/${base_branch}" "${feature_branches[@]/#/refs/heads/}" | tr '\n' ';')HEAD=${old_head}"
		current_state="$(git -C "$repo" config --local --get branch.local-build.sync-state 2>/dev/null || true)"

		if [ "$(git -C "$repo" branch --show-current)" = "local-build" ] \
			&& [ -z "$(git -C "$repo" status --porcelain)" ] \
			&& [ "$desired_state" = "$current_state" ]; then
			log_sub "'$name' ($base_branch): 'local-build' already up to date (preserving mtimes)"
			return 0
		fi

		log_sub "Rebuilding '$name' 'local-build' from '$base_branch'"
		if [ "$repo" = "$OPENWRT_DIR" ]; then
			find "$OPENWRT_DIR/package" -name "0990-local-build.patch" -delete 2>/dev/null || true
		fi
		git -C "$repo" checkout -q -B local-build "$base_branch"
		for br in "${feature_branches[@]}"; do
			log_sub "  merging '$br'"
			if ! git -C "$repo" merge --no-edit -q "$br"; then
				if [ -z "$(git -C "$repo" diff --name-only --diff-filter=U)" ]; then
					log_sub "  auto-resolved conflict for '$br' via git rerere"
					git -C "$repo" add -A
					git -C "$repo" commit --no-edit -q
				else
					log_err "Merge conflict merging '$br' in '$name'."
					log_sub "Resolve conflicts in $repo, stage and commit them (git -C \"$repo\" add -A && git -C \"$repo\" commit --no-edit), then re-run."
					exit 1
				fi
			fi
		done

		local final_head
		final_head=$(git -C "$repo" rev-parse HEAD)
		desired_state="$(git -C "$repo" for-each-ref --format='%(refname:short)=%(objectname)' \
			"refs/heads/${base_branch}" "${feature_branches[@]/#/refs/heads/}" | tr '\n' ';')HEAD=${final_head}"
		git -C "$repo" config --local branch.local-build.sync-state "$desired_state"
	fi

	# Record if this repo is a src-link feed in openwrt/feeds.conf and its HEAD or index changed
	if [ -f "$OPENWRT_DIR/feeds.conf" ]; then
		local feed_name
		feed_name=$(awk -v p="$(readlink -f "$repo")" '
			$1 == "src-link" {
				gsub(/\/+$/, "", $3)
				if ($3 == p) { print $2; exit }
			}
		' "$OPENWRT_DIR/feeds.conf")

		if [ -n "$feed_name" ]; then
			if [ "$old_head" != "$(git -C "$repo" rev-parse HEAD)" ] || [ ! -d "$OPENWRT_DIR/feeds/${feed_name}.tmp" ]; then
				FEEDS_CHANGED+=("$feed_name")
			fi
		fi
	fi
}

log "Merging feature branches into 'local-build'"
for name in $(list_dev_repos); do
	sync_local_build "$name" "$DEV_DIR/$name"
done

if [ ${#FEEDS_CHANGED[@]} -gt 0 ]; then
	log_sub "Feed commits changed in (${FEEDS_CHANGED[*]}); refreshing feed index"
	"$OPENWRT_DIR/scripts/feeds" update "${FEEDS_CHANGED[@]}"
	"$OPENWRT_DIR/scripts/feeds" install -a
fi
```

## 3. Exporting Local C-Package Patches (`export-patches`)

Automatically matches any standalone OpenWrt C repositories in `~/openwrt-dev/` (such as `netifd`, `procd`, `ubox`, or `ucode`) against `openwrt/package/**/Makefile` via `PKG_SOURCE_URL`, exports `base..HEAD` as `0990-local-build.patch` (skipping commits whose subjects already exist in upstream patches), and cleans `build_dir` only when a patch actually changes.

```bash
#!/usr/bin/env bash
set -euo pipefail

# shellcheck source=lib.sh
source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/lib.sh"
enable_err_trap

usage() {
	cat <<EOF
Usage: ${0##*/} [-h]

Export local commits (base..HEAD) from standalone OpenWrt C repositories in
\$DEV_DIR as 0990-local-build.patch overlays under openwrt/package/**/patches,
skipping duplicate upstream subjects and cleaning build_dir when patches change.

Options:
  -h, --help  Show this help message and exit

Environment:
  DEV_DIR       Workspace root containing repositories (default: ~/openwrt-dev)
  OPENWRT_DIR   Path to OpenWrt buildroot (default: $DEV_DIR/openwrt)
EOF
}

case "${1:-}" in
	-h|--help) usage; exit 0 ;;
esac

find_package_dir() {
	local name="$1"
	local repo="$2"

	# Normalize upstream (or origin) remote to 'owner/repo.git' or 'repo.git'
	local remote_url slug
	remote_url=$(git -C "$repo" remote get-url upstream 2>/dev/null || git -C "$repo" remote get-url origin 2>/dev/null || true)
	slug=$(printf '%s' "$remote_url" | sed -E 's#^(git@[^:]+:|https?://[^/]+/)##; s#\.git$##')

	local mk=""
	if [ -n "$slug" ]; then
		mk=$(grep -rlE "^[[:space:]]*PKG_SOURCE_URL[[:space:]]*[:+?]?=.*(/|:)${slug}(\.git)?([[:space:]]|$)" "$OPENWRT_DIR/package" --include=Makefile 2>/dev/null | head -n1 || true)
	fi
	if [ -z "$mk" ]; then
		mk=$(grep -rlE "^[[:space:]]*PKG_NAME[[:space:]]*[:+?]?=[[:space:]]*${name}([[:space:]]|$)" "$OPENWRT_DIR/package" --include=Makefile 2>/dev/null | head -n1 || true)
	fi
	[ -n "$mk" ] || mk=$(find "$OPENWRT_DIR/package" -mindepth 2 -maxdepth 4 -type d -name "$name" -exec test -f '{}/Makefile' \; -print -quit 2>/dev/null || true)
	[ -n "$mk" ] || return 1

	[[ "$mk" == */Makefile ]] && mk="${mk%/Makefile}"
	printf '%s\n' "${mk#"$OPENWRT_DIR"/}"
}

is_src_link_repo() {
	local repo_path
	repo_path=$(readlink -f "$1")
	[ -f "$OPENWRT_DIR/feeds.conf" ] || return 1
	awk -v p="$repo_path" '$1 == "src-link" { gsub(/\/+$/, "", $3); if ($3 == p) found=1 } END { exit !found }' "$OPENWRT_DIR/feeds.conf"
}

export_local_patch() {
	local label="$1"
	local repo="$DEV_DIR/$1"
	local pkg_rel="$2"
	local patch_dir="$OPENWRT_DIR/$pkg_rel/patches"

	mkdir -p "$patch_dir"

	local base_branch
	base_branch=$(get_base_branch "$repo")

	# Collect Subject lines from existing upstream patches in OpenWrt (excluding 099*)
	local existing_subjects="" pfile
	shopt -s nullglob
	for pfile in "$patch_dir"/*.patch; do
		case "${pfile##*/}" in
			099*.patch) continue ;;
		esac
		existing_subjects+="$(awk '
			/^Subject: / {
				sub(/^Subject: (\[PATCH[^]]*\] )?/, "")
				subj = $0
				in_subj = 1
				next
			}
			in_subj && /^[ \t]/ {
				sub(/^[ \t]+/, " ")
				subj = subj $0
				next
			}
			in_subj { print subj; in_subj = 0 }
			END { if (in_subj) print subj }
		' "$pfile")"$'\n'
	done
	shopt -u nullglob

	local has_duplicates=0 sha subj
	while IFS='|' read -r sha subj; do
		[ -z "$sha" ] && continue
		if printf '%s' "$existing_subjects" | grep -Fqx "$subj"; then
			log_sub "$label: skipping duplicate patch already in OpenWrt ($subj)"
			has_duplicates=1
		fi
	done < <(git -C "$repo" log --reverse --no-merges --format='%H|%s' "${base_branch}..HEAD")

	local tmp_patch
	tmp_patch="$(mktemp)"

	if [ "$has_duplicates" -eq 0 ]; then
		git -C "$repo" diff "${base_branch}..HEAD" > "$tmp_patch"
	else
		local tmp_wt
		tmp_wt="$(mktemp -d)"
		git -C "$repo" worktree add --detach -q "$tmp_wt" "$base_branch"
		while IFS='|' read -r sha subj; do
			[ -z "$sha" ] && continue
			printf '%s' "$existing_subjects" | grep -Fqx "$subj" && continue
			git -C "$tmp_wt" cherry-pick --no-commit "$sha" >/dev/null
		done < <(git -C "$repo" log --reverse --no-merges --format='%H|%s' "${base_branch}..HEAD")
		git -C "$tmp_wt" diff HEAD > "$tmp_patch"
		git -C "$repo" worktree remove --force "$tmp_wt"
	fi

	local target_patch="$patch_dir/0990-local-build.patch"
	if [ -f "$target_patch" ] && cmp -s "$tmp_patch" "$target_patch"; then
		rm -f "$tmp_patch"
		log_sub "$label: patch unchanged"
		return 0
	fi

	rm -f "$patch_dir"/099*.patch
	mv "$tmp_patch" "$target_patch"
	log_sub "$label: updated $pkg_rel/patches/0990-local-build.patch -> cleaning build_dir"

	local pkg_name
	pkg_name=$(sed -n 's/^[[:space:]]*PKG_NAME[[:space:]]*[:+?]\?=[[:space:]]*//p' "$OPENWRT_DIR/$pkg_rel/Makefile" | head -n1)
	# shellcheck disable=SC2086
	rm -rf "$OPENWRT_DIR"/build_dir/target-*/"$label"-* \
	       ${pkg_name:+"$OPENWRT_DIR"/build_dir/target-*/"$pkg_name"-* "$OPENWRT_DIR"/build_dir/host/"$pkg_name"-*}
}

log "Exporting local C-repo patches"
for name in $(list_dev_repos); do
	repo="$DEV_DIR/$name"
	[ -x "$repo/scripts/feeds" ] && continue
	is_src_link_repo "$repo" && continue

	pkg_rel=$(find_package_dir "$name" "$repo" || true)
	if [ -z "$pkg_rel" ]; then
		log_sub "$name: no matching OpenWrt package Makefile found (skipping)"
		continue
	fi

	export_local_patch "$name" "$pkg_rel"
done
```

## 4. Expanding Config & Building Firmware (`build`)

Runs `merge-branches` and `export-patches` automatically (skip with `./build --no-prep`), prompts for a `.diffconfig` target (or `all`), preserves `.config` modification times when inputs are unchanged, builds the image, and reports flash-partition size overflows if no firmware binary is generated.

```bash
#!/usr/bin/env bash
set -euo pipefail

# shellcheck source=lib.sh
source "$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)/lib.sh"
enable_err_trap

unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY STAGING_DIR

JOBS="${JOBS:-$(nproc)}"
BUILD_START_TS=$SECONDS

SKIP_PREP=0
if [ "${1:-}" = "--no-prep" ]; then
	SKIP_PREP=1
	shift
fi

usage() {
	cat <<EOF
Usage: ${0##*/} [--no-prep] [-h] [all | CONFIG...]

Run merge-branches and export-patches, expand one or more .diffconfig files
from \$CONFIG_DIR (preserving .config mtime when inputs are unchanged), and
build firmware images.

Arguments:
  all       Build all .diffconfig targets in \$CONFIG_DIR
  CONFIG    Config name(s) from \$CONFIG_DIR (interactive menu if omitted)

Options:
  --no-prep   Skip merge-branches and export-patches before building
  -h, --help  Show this help message and exit

Environment:
  DEV_DIR       Workspace root containing repositories (default: ~/openwrt-dev)
  OPENWRT_DIR   Path to OpenWrt buildroot (default: $DEV_DIR/openwrt)
  CONFIG_DIR    Directory containing .diffconfig files (default: $DEV_DIR/configs)
  JOBS          Parallel make jobs, e.g. JOBS=32 for distcc/icecc (default: nproc)
EOF
}

for arg in "$@"; do
	case "$arg" in
		-h|--help) usage; exit 0 ;;
	esac
done

select_configs() {
	shopt -s nullglob
	local -a all_cfgs=("$CONFIG_DIR"/*.diffconfig)
	shopt -u nullglob

	if [ $# -gt 0 ]; then
		local arg cfg
		for arg in "$@"; do
			if [ "$arg" = "all" ]; then
				[ ${#all_cfgs[@]} -gt 0 ] || { log_err "No .diffconfig files in $CONFIG_DIR"; exit 1; }
				SELECTED_CONFIGS=("${all_cfgs[@]##*/}")
				return
			fi
			cfg="${arg%.diffconfig}.diffconfig"
			[ -f "$CONFIG_DIR/$cfg" ] || { log_err "Config not found: $CONFIG_DIR/$cfg"; exit 1; }
			SELECTED_CONFIGS+=("$cfg")
		done
		return
	fi

	local -a menu=()
	local f
	[ ${#all_cfgs[@]} -gt 1 ] && menu+=("all")
	[ -f "$OPENWRT_DIR/.config" ] && menu+=("(keep current .config)")
	for f in "${all_cfgs[@]}"; do
		menu+=("$(basename "$f")")
	done

	if [ ${#menu[@]} -eq 0 ]; then
		log_err "No .config found and no .diffconfig files in $CONFIG_DIR"
		exit 1
	fi

	local choice
	choice=$(select_menu "Select build configuration:" "${menu[@]}")

	if [ "$choice" = "all" ]; then
		SELECTED_CONFIGS=("${all_cfgs[@]##*/}")
	elif [ "$choice" = "(keep current .config)" ]; then
		SELECTED_CONFIGS=("__KEEP__")
	else
		SELECTED_CONFIGS=("$choice")
	fi
}

find_target_images() {
	local dir="$1"
	[ -d "$dir" ] || return 0
	find "$dir" -maxdepth 1 -type f \( -name "*.bin" -o -name "*.img" -o -name "*.img.gz" -o -name "*.tar" -o -name "*.ubi" -o -name "*.itb" \) | sort
}

if [ "$SKIP_PREP" -eq 0 ]; then
	[ -x "$DEV_DIR/merge-branches" ] && "$DEV_DIR/merge-branches"
	[ -x "$DEV_DIR/export-patches" ] && "$DEV_DIR/export-patches"
fi

SELECTED_CONFIGS=()
select_configs "$@"

cd "$OPENWRT_DIR"

for cfg in "${SELECTED_CONFIGS[@]}"; do
	TARGET_START_TS=$SECONDS

	if [ "$cfg" = "__KEEP__" ]; then
		log "Expanding existing .config"
		make defconfig </dev/null
	else
		log "Expanding configuration: $cfg"
		if [ ! -f .config ] || [ ! -f .config.last-input ] \
			|| [ .config -nt .config.last-input ] \
			|| [ tmp/.config-package.in -nt .config ] \
			|| ! cmp -s "$CONFIG_DIR/$cfg" .config.last-input; then
			cp "$CONFIG_DIR/$cfg" .config
			make defconfig </dev/null
			cp "$CONFIG_DIR/$cfg" .config.last-input
		else
			log_sub "Config $cfg unchanged; keeping existing .config mtime"
		fi
	fi

	TARGET_BOARD="$(sed -n 's/^CONFIG_TARGET_BOARD="\([^"]*\)"/\1/p' .config)"
	TARGET_SUBTARGET="$(sed -n 's/^CONFIG_TARGET_SUBTARGET="\([^"]*\)"/\1/p' .config)"
	ARCH_PACKAGES="$(sed -n 's/^CONFIG_TARGET_ARCH_PACKAGES="\([^"]*\)"/\1/p' .config)"
	BIN_DIR="$OPENWRT_DIR/bin/targets/${TARGET_BOARD}/${TARGET_SUBTARGET}"

	find_target_images "$BIN_DIR" | xargs -r rm -f

	log "Building ${TARGET_BOARD}/${TARGET_SUBTARGET} (-j$JOBS)"
	WORLD_LOG="$(mktemp)"
	make -j"$JOBS" V=s </dev/null 2>&1 | tee "$WORLD_LOG"

	mapfile -t GENERATED_IMAGES < <(find_target_images "$BIN_DIR")

	if [ ${#GENERATED_IMAGES[@]} -eq 0 ]; then
		log_err "No firmware images generated in bin/targets/${TARGET_BOARD}/${TARGET_SUBTARGET}/ (image likely exceeded flash size limit)"
		grep -E 'is too big:|too big by' "$WORLD_LOG" | awk '!seen[$0]++' >&2 || true

		ROOTFS_DIR="$OPENWRT_DIR/build_dir/target-${ARCH_PACKAGES}_musl/root-${TARGET_BOARD}"
		if [ -d "$ROOTFS_DIR" ]; then
			log_sub "Largest files in ${ROOTFS_DIR#"$OPENWRT_DIR"/}:"
			find "$ROOTFS_DIR" -type f -printf '%10s  %P\n' | sort -rn | head -n 20 >&2 || true
		fi
		rm -f "$WORLD_LOG"
		exit 1
	fi
	rm -f "$WORLD_LOG"

	TARGET_ELAPSED=$(( SECONDS - TARGET_START_TS ))
	log "Build complete for ${TARGET_BOARD}/${TARGET_SUBTARGET} in $(( TARGET_ELAPSED / 60 ))m $(( TARGET_ELAPSED % 60 ))s"
	for img in "${GENERATED_IMAGES[@]}"; do
		log_sub "${img#"$OPENWRT_DIR"/} ($(du -h "$img" | cut -f1))"
	done
done

if [ ${#SELECTED_CONFIGS[@]} -gt 1 ]; then
	TOTAL_ELAPSED=$(( SECONDS - BUILD_START_TS ))
	log "All ${#SELECTED_CONFIGS[@]} builds finished in $(( TOTAL_ELAPSED / 60 ))m $(( TOTAL_ELAPSED % 60 ))s"
fi
```

### Tips for Incremental LuCI Builds

* **Enable `git rerere`:** Run `git config rerere.enabled true` inside `~/openwrt-dev/luci` and `~/openwrt-dev/openwrt` so Git remembers how you resolved merge conflicts between overlapping PR branches across future rebuilds.
* **Rebuild single packages fast:** If you only modified one LuCI app and already have a compiled buildroot, you can skip the full `make` and rebuild just that package:
  ```bash
  make package/feeds/luci/luci-app-example/compile V=s
  ```
  The resulting `.ipk` or `.apk` package will be written to `bin/packages/<arch>/luci/` for quick installation on your test device.
