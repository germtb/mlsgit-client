# Encrypted Repository (mlsgit)

This repository's content files are end-to-end encrypted with `mlsgit` (OpenMLS + SGitChar).
To join this repository:

```sh
mlsgit join --name <your-name>
git push -u origin welcome/<your-member-id>
# Ask an existing member to approve with: mlsgit welcome <your-member-id> --expect-fp <your-kp-fp>
mlsgit join --expect-member-fp <welcomer-fp>
```

Already joined on this machine? Run `mlsgit attach`.
Check current state anytime with `mlsgit status`.
