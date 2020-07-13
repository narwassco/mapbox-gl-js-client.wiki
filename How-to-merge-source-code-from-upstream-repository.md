```sh
git clone git@github.com:kirui-max/mapbox-gl-js-client.git
cd mapbox-gl-js-client
git remote add upstream https://github.com/narwassco/mapbox-gl-js-client.git
git fetch upstream
git checkout master
git merge upstream/master
git push origin master
```

Please make sure you configured your SSH setting for Github, otherwise you will fail to push your repository.

You can see how to add your ssh key in Github [here](https://docs.github.com/en/enterprise/2.15/user/articles/adding-a-new-ssh-key-to-your-github-account).

If you just want to delete forked repository, please see instructions [here](https://docs.github.com/en/enterprise/2.16/user/github/administering-a-repository/deleting-a-repository)