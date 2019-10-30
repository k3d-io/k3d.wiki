# k3d wiki

## Generate the sidebar

- Install [adriantanasa/github-wiki-sidebar](https://github.com/adriantanasa/github-wiki-sidebar): `npm install github-wiki-sidebar -g`
- Generate Sidebar: `github-wiki-sidebar --silent` (alternatively combined with a direct push using the `--git-push` flag)

### File Names

- Files which contain subsections (childs) of a parent section are named like this: `<parent>:-<child>.<ext>`
  - Example:
    - Parent: `Examples.md`
    - Child: `Examples:-Expose-Services.md`
