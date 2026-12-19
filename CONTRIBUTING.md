# Contributing to Awesome Rattle

We look for projects that teach a specific idea about Rattle or AnTT. A small example with a readable proof can be more useful than a large codebase. There is no star threshold.

## Suggest a project

[Fill out the project form](https://github.com/rattlelang/awesome-rattle/issues/new?template=project.yml) if you prefer not to edit Markdown. Include a direct link to the file, exercise or demonstration you would show a new reader. You can suggest your own work. Please mention your involvement.

## What makes a strong entry

- The project is public and has working documentation. A reader can reproduce the example or follow the argument from source.
- It adds something readers cannot already find here. Explain the difference from the closest existing entry.
- For proof claims, point to the relevant contract, proof or build target. Distinguish standalone AnTT models, tests and unchecked builds from a verified executable.
- For tools, link to a concrete example of the tool in use. For learning material, link to a lesson or exercise.

We skip mirrors, link collections without original material, promotional copy and projects that only mention Rattle. An early prototype is welcome when its limits are clear.

## Open a pull request

1. Search the [list](README.md) and [open suggestions](https://github.com/rattlelang/awesome-rattle/issues) for duplicates.
2. Edit the README on a fork. Add one entry in the most relevant section, in alphabetical order. The introductory reading sequence is in learning order.
3. Use the project’s name, its canonical HTTPS URL and one concrete sentence ending in a period. Leave out star counts, badges and ratings.

   ```markdown
   - [Project name](https://github.com/owner/project) - Shows how a loop invariant keeps a queue within its capacity.
   ```

4. Preview the Markdown and open the links. Run `python3 .github/check.py` locally if you have Python 3.11 or newer. GitHub also runs the check on pull requests.
5. Open a pull request with a short title such as “Add a queue invariant tutorial”. Explain what to read first and disclose any affiliation.

A maintainer reviews relevance, documentation, originality and the scope of claims before merging. Passing the automated checks does not guarantee inclusion. By contributing, you agree to the [code of conduct](CODE_OF_CONDUCT.md) and to release your contribution under [CC0](LICENSE). Linked projects keep their own licenses.

## Fix an entry

[Report an outdated link or inaccurate description](https://github.com/rattlelang/awesome-rattle/issues/new?template=correction.yml) or send a focused correction. Include a replacement URL or a link to supporting evidence when available.
