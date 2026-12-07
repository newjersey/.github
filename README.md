# .github

Default community health files for repositories in this organization.

GitHub automatically uses the files in this repository for any repo in the organization that 
doesn't have its own version. Nothing is copied into other repos: the defaults are served 
live from here, so changes take effect org-wide as soon as they're merged to the default branch.

## What's included

```
.github/
├── README.md                    ← this file (not inherited by other repos)
├── PULL_REQUEST_TEMPLATE.md     ← default pull request template
└── ISSUE_TEMPLATE/
    ├── bug.yml           ← bug report form
    └── issue.md        ← default / general issue form
```

| File | Purpose |
| --- | --- |
| `PULL_REQUEST_TEMPLATE.md` | Prefills the description of every new pull request. |
| `ISSUE_TEMPLATE/bug.yml` | Structured form for reporting bugs. |
| `ISSUE_TEMPLATE/issue.md` | Catch-all form for feature requests, questions, and tasks. |

## How overrides work

Defaults apply **per file type**. A repository that has its own version of a file uses only its 
local version, and nothing from here is merged in.

- A repo with its own `ISSUE_TEMPLATE/` folder ignores **all** of the org issue templates, including any `config.yml` file.
- A repo with its own `PULL_REQUEST_TEMPLATE.md` ignores the org PR template.
- To move a repo back to the org defaults, delete its local template files.

## Notes

- This repository must remain **public** for the defaults to apply, including to private repositories in the org.
- Templates are suggestions, not enforcement. Contributors can edit or delete the prefilled text.
- `LICENSE` files and workflows are **not** inherited from this repo and must be added to each repository individually.

## References

- [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [Configuring issue templates](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/configuring-issue-templates-for-your-repository)
- [Creating a pull request template](https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/creating-a-pull-request-template-for-your-repository)
