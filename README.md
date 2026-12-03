# Welcome World

A small HTML and CSS site used to practise our Git workflow: feature branches, staging, and production.

## Project structure

```
welcome-world/
├── .github/
│   ├── CODEOWNERS                # who reviews changes
│   └── pull_request_template.md  # checklist shown on every pull request
├── css/
│   └── styles.css                # site styles
├── docs/
│   └── branching.md              # how we branch, release and hotfix
├── images/                       # site images
├── .editorconfig                 # shared editor settings
├── .gitignore                    # files Git should never commit
├── CHANGELOG.md                  # what changed in each release
├── index.html                    # the home page
└── README.md                     # this file
```

## Run it locally

Open `index.html` in your browser. No build step or install is needed.

## Branches

| Branch | Purpose | How changes arrive |
| --- | --- | --- |
| `production` | What's live | Release PR from `staging`, or a hotfix PR |
| `staging` | Where changes are tested | PR from a `feature/...` branch |
| `feature/...` | One change at a time | Your commits |
| `hotfix/...` | Urgent production fix | Your commits, branched from `production` |

See [docs/branching.md](docs/branching.md) for the full steps.

## Making a change

```bash
git checkout staging
git pull
git checkout -b feature/<ticket>-<short-description>
# edit, then:
git add .
git commit -m "Describe the change"
git push -u origin feature/<ticket>-<short-description>
```

Open a pull request into `staging`, get it reviewed, and merge it.
