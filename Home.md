# Publishing

This plugin is developed and maintained by Magently [in a fork](https://github.com/magently/doofinder-magento2-es-compat).

To publish a new version, their repo must be configured as a new remote in your local copy of the main repo.

```sh
$ git remote add magently https://github.com/magently/doofinder-magento2-es-compat.git
$ git remote -v                                                                                                                                              
magently	https://github.com/magently/doofinder-magento2-es-compat.git (fetch)
magently	https://github.com/magently/doofinder-magento2-es-compat.git (push)
origin	git@github.com:doofinder/doofinder-magento2-es-compat.git (fetch)
origin	git@github.com:doofinder/doofinder-magento2-es-compat.git (push)
```

**Notice:** We're not going to push changes to the `magently` remote but won't do anything special to disable pushing for it.

```sh
# fetch tags from magently repo
$ git fetch --tags magently
# push tags to origin
$ git push --tags origin
```