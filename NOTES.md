# Notes

## What I put in CLAUDE.md, and why

I used the 3 recommended sections: commands, architecture and conventions and added 2 additional ones: working with me and scope.

"Commands" is built on the repos readme, such is the "scope"
"Working with me" is my personal preference of interaction with claude inspired by the Explanatory output style (`/config` → Output style) since I am new to coding
"Architecture" explains how the files work together and how a request flows through server.js -> routes/ -> db/store.js


## What I deliberately left out, and why

Anything that is self explanatory, can be reasonably inferred by Claude, general advice that Claude most likely knows

## Permission rules

allow = safe commands used constantly (tests, lint, git status/diff);
ask = git push, because it publishes to GitHub;
deny = reading .env, force-push, rm -rf.

## What could go wrong without the deny rules

Claude could read secrets from .env and repeat them in chat or a commit;
a force-push can overwrite history on GitHub; rm -rf deletes permanently.

## Extra: .gitignore fix

leading spaces meant .env and .claude/settings.local.json were NOT ignored;
verified with `git check-ignore -v`

## Verification

 /memory shows CLAUDE.md loaded, /permissions shows the rules. 
