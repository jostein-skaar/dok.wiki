La meg skrive det ned, så kanskje jeg husker det.

## Fra master til main i git
```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

## git config
```
[alias]
	pushf = push --force-with-lease
	co = checkout
	pub = "!f() { git push --set-upstream origin $(git rev-parse --abbrev-ref HEAD); }; f" # publish current branch to origin
	purge = "!f(){ git branch -vv | grep ': gone]' | gawk '{print $1}' | xargs git branch -D; }; f" # Remove branches with a deleted remote
	reset-origin = !git fetch origin && git reset --hard origin/$(git branch --show-current)
	diffy = diff --no-index

[rerere]
	enabled = true
	autoUpdate = true
```

### Egne profiler for forskjellige filområder
Legg til dette i git config-en:
```
[includeIf "gitdir:C:/X/"]
	path = C:/Users/USERNAME/.gitconfig_PROFILE
```
Hvor .gitconfig_PROFILE er en vanlig config hvor man kan overskrive for eksempel user:
```
[user]
	name = NAME
	email = EMAIL
```
