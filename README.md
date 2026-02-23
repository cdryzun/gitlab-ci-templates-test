# gitlab-ci-templates-test

MVP test repository for verifying remote include functionality.

## Structure

```
.
├── .gitlab-ci.yml          # Entry point (includes templates/main.yml)
├── templates/
│   └── main.yml            # Main template (includes vars/default.yml, jobs/build.yml)
├── vars/
│   └── default.yml         # Default variables
└── jobs/
    └── build.yml           # Build job definition
```

## Include Chain

```
.gitlab-ci.yml (remote: templates/main.yml)
    └── templates/main.yml
            ├── remote: vars/default.yml
            └── remote: jobs/build.yml
```

## Test Steps

1. Push this repo to GitHub
2. Create a GitLab project
3. Copy `.gitlab-ci.yml` content to the GitLab project
4. Run pipeline to verify all remote includes work
