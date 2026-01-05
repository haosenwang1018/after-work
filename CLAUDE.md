# Claude Code Instructions

## About This Repository

This is a **project index/portfolio** repository. It serves as a central directory linking to all independent project repositories.

## Local Structure

```
after-work/                  ← This index repo (github.com/haosenwang1018/after-work)
├── README.md                ← Project index table
├── CLAUDE.md
├── .gitignore
├── project-a/               ← Separate git repo → github.com/haosenwang1018/project-a
├── project-b/               ← Separate git repo → github.com/haosenwang1018/project-b
└── ...
```

Each subdirectory is an **independent git repository** with its own GitHub remote.

## When Creating a New Project

1. Create a subdirectory under `after-work/` (e.g., `after-work/new-project/`)
2. Initialize git inside the subdirectory: `git init`
3. Create a GitHub repository: `haosenwang1018/new-project`
4. Link and push the subdirectory to its own GitHub repo
5. **Update README.md** in this index repository:

```markdown
| Project | Description | Status | Link |
|---------|-------------|--------|------|
| new-project | Brief description | Building | [Repo](https://github.com/haosenwang1018/new-project) |
```

## Status Options

`Idea` | `Building` | `Live` | `Paused` | `Archived`

## Important

- This repo only contains: README.md, CLAUDE.md, .gitignore
- All project code lives in subdirectories with their own git repos
- The .gitignore ensures subdirectories are not tracked by this index repo
