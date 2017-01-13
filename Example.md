After [installing](https://github.com/zeit/release) the package, move into the directory of your project:

```bash
cd <your-projects-path>
```

Inside the directory, make sure you've committed and pushed everything:

```bash
git status
```

If it says "your branch is up-to-date", you're fine. Otherwise, please commit things that haven't already been committed and push the remaining commits to the origin.

Once you're sure that the branch is up-to-date, create a new [Git Tag](https://git-scm.com/book/en/v2/Git-Basics-Tagging) and push it:

```bash
git tag <version-number>
git push --tags
```

_You can also use [`npm version`](https://docs.npmjs.com/cli/version) to bump the version and then run `git push --tags`._

Now you're good to run this command (which will create a [GitHub Release](https://help.github.com/articles/creating-releases/) for you):

```bash
release
```

Done! 🎉 It's that easy.