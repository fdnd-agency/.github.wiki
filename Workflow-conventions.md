## The Girl / Boy Scout Rule
_"The Boy Scout Rule advocates for continuous improvement in code quality with each change made. Rather than waiting for designated cleanup periods, developers strive to leave the codebase better than they found it, even if it’s just a small enhancement."_

[The Girl / Boy Scout Rule in Software Development](https://medium.com/@mas-al/the-boy-scout-rule-in-software-development-f94a11c5cfa1)

## Write a good README.md
_"Have you ever wondered what makes a good README? The kind that stands out, draws you in, and most importantly, helps you understand the project?"_

[How to write a perfect readme for your GitHub project](https://dev.to/mfts/how-to-write-a-perfect-readme-for-your-github-project-59f2)

## Branching strategy
At FDND we use [The Git Flow workflow](https://www.gitkraken.com/learn/git/git-flow#the-git-flow-workflow) as a branching strategy.

![Git Flow workflow visualized](https://www.gitkraken.com/wp-content/uploads/2021/03/git-flow-4.svg)

Bron: https://www.gitkraken.com/learn/git/git-flow#the-git-flow-workflow

### Archiving branches

We like to keep an archive of code written in the past. Using GitHub tags we can archive code that we can restore whenever we need it but move it out of our branching strategy. To archive a branch use the following steps:

1. Tag the branch to be archived: ```git tag archive/sprintjuly2010 sprintjuly2010```
2. Delete the branch: ```git branch -d sprintjuly2010```
3. Push the branch deletion to origin: ```git push origin :sprintjuly2010```
4. Push the new tag to origin: ```git push --tags```

If you want to restore archived code use the following command:

1. Restore a deleted branch from a tag: ```git checkout -b sprintjuly2010 archive/sprintjuly2010```

## Commits

We embrace a certain way of writing commits, we use conventional commits, optional gitmojis and mandatory referencing of the linked issue. These practices are described below.

### Committing strategy
> Committing often is very useful. It’s useful to commit every time you write code that you want to keep. You can even use temporary commits with messages such as "wip" (work in progress)." - [Version Control Tips door Spyros Argalias](https://programmingduck.com/articles/version-control-commit-early-push-once)

### Conventional Commits  
At FDND Agency, because of Semantic Versioning, we use [conventional commits](https://www.conventionalcommits.org/en/v1.0.0/). Conventional commit is a specification, a set of rules that have to be followed when writing commit messages.

#### Allowed Commit types
- `build: ...` Changes that affect the build system or external dependencies
- `chore: ...` Changes to the build process or auxiliary tools and libraries such as documentation generation
- `ci: ...` Changes to CI configuration files and scripts (GitHub Actions, `netlify.toml`)
- `docs: ...` Changes to documentation, eg: `Readme.md`, `Handover.md` or Figma files or design rationale in the Wiki
- `feat: ...` Implementing a new feature
- `fix: ...` Fix for a bug, style or layout issue  
- `perf: ...` A code change that improves performance
- `refactor: ...` A code change that neither fixes a bug nor adds a feature but improves structure or readability
- `style: ...` Changes that affect readability but not the working of the code (source formatting, adding tabs or newline)
- `test: ...` Adding missing or correcting existing tests

### Reference issues in commits
Add the corresponding #issue-number to your commit messages for easy reference.

### Gitmoji
Optionally use the [use gitmoji in commit messages](https://gitmoji.dev/) commit strategy as a visual add-on for conventions commits 😍

The commit message should be structured as follows: `<type>[optional scope]: <description> [optional gitmoji] <issue-number>`

#### Examples

A few examples for Frontend changes from our very own agency

- [refactor: Deduplicated marker popup creation to helper function 🧑‍💻](https://github.com/fdnd-agency/atlas4045/commit/f759aa484002c83896e3c86eae80503e50d3c731)
- [style: Formatting toegepast in src bestanden #91](https://github.com/fdnd-agency/toolgankelijk/commit/a0db5ce2e8288dcaa8ae5c266063c785e43970f4)
- [feat: animals uit de database worden nu opgehaald en weergegeven in de dropdown #213](https://github.com/fdnd-agency/tumimundo/commit/849984b90c3c731b8cc740bc3d3968fe182486b6)
- [fix: header font maat veranderd 🐛 #394](https://github.com/fdnd-agency/biebinbloei.nl/commit/6dd1bb24d362676141482ee49351a30ef7fd8002)




Bron: [Mastering commit messages](https://dev.to/itxshakil/commit-like-a-pro-a-beginners-guide-to-conventional-commits-34c3#bonus-tips-mastering-commit-message-references)

### Bronnen
* [Automating Versioning and Releases Using Semantic Release](https://medium.com/agoda-engineering/automating-versioning-and-releases-using-semantic-release-6ed355ede742) 
* [use gitmoji in commit messages](https://gitmoji.dev/)  
* [](https://dev.to/itxshakil/commit-like-a-pro-a-beginners-guide-to-conventional-commits-34c3)

## Semantic versioning (🏗️ work in progress)
1. MAJOR version is incremented when you make any breaking change
2. MINOR version is incremented when you add a new feature/functionality
3. PATCH version is incremented when you make bug fixes

## Pull Request

We use a [pull Request template](https://github.com/fdnd-agency/.github/blob/main/pull_request_template.md) which you automagically get when creating a PR in one of our repositories.

Please make sure you follow the following rules:

* Write small PR's
* Review your own PR first
* Provide context and guidance

### Bron
[Helping others review your changes](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/getting-started/helping-others-review-your-changes)

## Change log

In the change log (CHANGELOG.md) notable changes in a project are documented on a daily basis. Notable changes can be; new features, bug fixes, and updates. It helps developers track the project's progress over time. 
**example**

```md
# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]
### Added
- Feature description

### Changed
- Modification description

### Fixed
- Bug fix description

## [1.2.0] - 2024-01-31
### Added
- New API endpoint for user authentication.
- Dark mode support in UI.

### Changed
- Updated dependencies to the latest versions.

### Fixed
- Fixed broken navigation on mobile.

## [1.1.0] - 2023-12-15
### Added
- Introduced a search bar feature.

```


