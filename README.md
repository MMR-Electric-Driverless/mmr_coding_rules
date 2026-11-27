# Coding Rules

This is the team's rulebook and style guide for writing code. It applies to everyone.

AI is not forbidden. It is a tool, and like every tool it needs some rules. These rules apply whether or not you use AI, but without AI in the loop they are easier to follow.

## Definitions

- **PoC (Proof of Concept):** a personal build, meant for quick internal development and testing. Nobody else has to read it.
- **MVP (Minimum Viable Product):** any code or project that needs a review from at least one person other than the author.

A PoC should not be shared. If you need to share it (this is a team project, so most of the time you will), refactor it into an MVP first.

## 1. Ownership

1. **If you submit it, you own it.** You must be able to explain any line of your code during review. "The AI wrote it" is not an answer.
2. **You review your code before anyone else does.** Read your whole diff before opening a pull request. If you wouldn't want to review it, don't ask someone else to.
3. **You are responsible for testing it.** Code that has only been seen to compile is not finished.
4. **You maintain what you merge.** If your code breaks, you are the first person expected to fix it.

## 3. Git

Git is not just a way to upload projects to GitHub. It is a version control system, so use it as one.

1. **Each commit is a small checkpoint worth saving.** One logical change per commit.
2. **No huge commits.** Thousands of lines in one commit cannot be reviewed or reverted.
3. **Write commit messages that explain the change.** "fix", "update" and "wip" are not commit messages. We all lazy engineer do this, but remember that this is still wrong.
4. **Never commit generated files, build output, logs or secrets.** Use `.gitignore`.
5. **Don't push directly to `main`.** Work on a branch and merge through a pull request.

## 4. Writing code

1. **An MVP must be easy to read and understand.** Clear names and simple structure come before clever code.
2. **Comments explain *why*, not *what*.** If the code needs a comment to say what it does, rewrite the code. Keep comments to a minimum, but always explain non-obvious decisions, units, and hardware quirks.
3. **Don't duplicate code.** If the same logic is needed in more than one place, move it into a shared function or class instead of copying it.
4. **Use design patterns where they solve a real problem.** Use the patterns we already use in the codebase. Don't add abstraction layers that nothing needs yet.

## 5. Platforms

1. **The target machines run Linux.** Unless stated otherwise, everything must build and run on Linux.
2. **Mac and Windows support is optional and isolated.** Any adaptation for other platforms must sit behind compile-time guards (or the language's equivalent) so that it is never compiled on Linux.
