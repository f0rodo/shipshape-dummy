# shipshape-dummy

Minimal repo to try [shipshape](https://github.com/multiversal-ventures/shipshape) against a real GitHub repo.

1. Create this repo on GitHub (`shipshape-dummy`) and add `origin`:
   `git remote add origin https://github.com/YOU/shipshape-dummy.git`
2. Replace `team[].login` values in `planning/capacity.yaml` with real GitHub usernames on your team.
3. From this directory (with `gh` auth and the extension installed):

```bash
gh repo set-default   # pick this repo if prompted
gh shipshape doctor
gh shipshape status  --milestone "YOUR_MILESTONE"
gh shipshape predict --milestone "YOUR_MILESTONE"
```

Use `--repo owner/shipshape-dummy` if you run commands from another folder.
