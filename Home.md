# Mirror VTK Repo to build with GitHub Actions #

## Goal ##

This mirror repo was created to experiment with building VTK using GitHub actions
to later use it as a dependency for another project, which uses VTK.

It is planned to work with official releases. At the moment of writing it is VTK-9.0.1.


## Mirroring ##

Mirroring is done using local repo like this:

```
git clone --mirror https://gitlab.kitware.com/vtk/vtk.git vtk-mirror-for-github.git
cd vtk-mirror-for-github.git
git remote set-url --push origin https://github.com/DmitrySemikin/vtk-mirror.git
```

Now we can do

```
git fetch --prune
git push
```

note, that the second, will automatically do `git push --mirror`, because config has `remote.origin.mirror` set to `true`.

Instructions to mirror repo (also on github): [https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/duplicating-a-repository#mirroring-a-repository-in-another-location](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/duplicating-a-repository#mirroring-a-repository-in-another-location)

