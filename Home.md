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

