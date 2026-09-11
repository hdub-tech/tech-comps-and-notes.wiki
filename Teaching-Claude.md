## Context

_I had the horror realization that I need to start interviewing soon, and I remembered that my memory sucks. SOMEONE is going to ask me my thoughts on AI, and I already knew my answer: It's super useful for increasing my speed at things, but I need to watch its output closely, because it does some junior dev things I don't like. The answer I wouldn't have off the top of mind is "give me some examples" - so that is what this page is for. Most of it isn't earth shattering, just little isms._

---
### Memories

I've decided to just commit my user-level memories to my claude-vm, so you can see what bugs me there: https://github.com/hdub-tech/vagrantfiles/tree/main/claude/claude.defaults/memory

---
### Don't `rm -rf *`

This made me eye twitch.

<img width="1042" height="292" alt="image" src="https://github.com/user-attachments/assets/208159f5-d96d-440a-8e06-2fe76a1c1c13" />

---
### Stop being so verbose on PR bodies

I use PULL_REQUEST_TEMPLATEs heavily, [customized per project/repo/task](https://github.com/search?q=owner%3Ahdub-tech+path%3A.github%2FPULL_REQUEST_TEMPLATE.md+-is%3Afork&type=code). I generally have a Summary section, and even with a comment to the effect of "this does not need to be fully fleshed out - this is just a quick glance", Claude, when using the template, would write BOOKS about what was changed. 

I updated my comment to be "Be concise - Files Changed is source of truth" seemed to help somewhat.

---
### When checking for a relative path, check for leading '..', not a leading '/'

This was discovered while having Claude knock out a post-checkout git hook for me which would ensure that worktrees use relative paths for `gitdir`. I've started doing most of my dev work in a [VM which has Claude][claude-vm], with a mounted directory to the repo I am working with. I absolutely do not yet trust it with write git access, so I've generated some readonly PAT for the VM to make it useful. When creating a git worktree, gitdirs are all absolute paths, which is unhelpful on a mounted dir in a VM. (This will eventually be added to [my template-repo]).

<img width="959" height="259" alt="image" src="https://github.com/user-attachments/assets/6c00a873-2817-481e-8481-1ac19c17d917" />

---
### Trying to be too helpful and going outside of scope

Good thing Claude isn't doing a pentest

<img width="1710" height="624" alt="image" src="https://github.com/user-attachments/assets/396de01a-01cb-426f-b0ce-9796b75b5857" />

<!-- Links -->
[claude-vm]: https://github.com/hdub-tech/vagrantfiles/blob/4ef0fd475533e5baf71386c2db4efa17305a37c4/claude
[my template-repo]: https://github.com/hdub-tech/hdub-tech-repo-template