## Submodules

Individual repositories within the Napistu project can be used, tested, and developed independently. But, it can also be useful to bundle them together to make development more convenient (using relative paths to test data in tutorials, providing appropriate context to genAI). To do this, we use Git submodules. This [gist](https://gist.github.com/gitaarik/8735255) provides a nice overview of submodules. Basically, we store pointers to each of the repositories in the `lib/` directory.

To make use of submodules here are few handy reference commands:


```bash
# if have an old branch of cpr without the submodules setup
git submodule init

# update just submodules
git submodule update

# clone repo w/ submodules
git clone --recurse-submodules

# pull in branch changes and those in upstream submodules
git pull --recurse-submodules	
```