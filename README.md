berlinunited.github.io
======================
Code is mirrored from an internal repo


The site is built with [Zensical](https://zensical.org/) and configured in `zensical.toml`.

Install [uv](https://docs.astral.sh/uv/), then the dependencies
```bash
uv sync
```

## Local Development
To run the website locally run
```bash
uv run zensical serve
```

## Deployment
The GitLab CI deploys every push to the default branch. To deploy the website to github pages by hand run
```bash
uv run zensical build --clean
uv run ghp-import --no-jekyll --push site
```

This will modify the branch `gh-pages` and push it, which in turn we trigger github to show the new website. Sometimes
this can take a couple of minutes. Do not change the gh-pages branch manually!

If you cloned the repo via ssh and use a shh key that is not named id_rsa or is not at the standard location `~/.ssh` you have to specify your settings in a config file inside `~/.ssh`. Otherwise the push of the new changes can't work.
```
Host github.com
   HostName github.com
   IdentityFile ~/.ssh/my_private_key_name
   IdentitiesOnly yes
```

---
## Notes
- Example for building own plugins: https://docs.abinit.org/theory/noncollinear/ This could be used to add bibtex support
- Docs for Zensical: https://zensical.org/docs/
- Supported MkDocs plugins: https://zensical.org/docs/compatibility/mkdocs/plugins/ (plugins that are not listed there are ignored without a warning)
