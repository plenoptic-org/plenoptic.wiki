Our goal for this repo is to make a public python library, installable from PyPI (i.e., using `pip`), that contains a variety of synthesis algorithms and visual models, both for internal use and for the community.

Currently, the repo is private. The lab's standard way of doing things is to make code available once the associated project is published. This repo will contain code from many already-published projects, as well as from those currently under development, and so there are some questions we need to think about:

1. Where do you want the repo to be when we make it public and put it on PyPI? What do you think the minimum viable product looks like? For example, "it should contain working implementations of metamer, eigendistortion, geodesic, and MAD competition, along with three simple models, and documentation, tests, and tutorials for all of them."

2. We will need to publicize the project. Currently, my (Billy's) plan is to submit a poster to VSS and Cosyne (ideally, with associated projects so we can reference them), and to submit a paper to the [Journal of Open Source Software](https://joss.theoj.org/), which we'll use as the main doi for people to cite. How does this sound? Is there anywhere else we should submit?

3. Should we submit to conferences/journals at the same time as we make it public, or can we make it public first?

4. When is the earliest and the latest you are comfortable making the repo public? E.g.:
   - by September / some other month
   - by the time the first project using the code is presented at a conference
   - by the time the first project using the code has a preprint
   - by the time the first project using the code is published in a journal

3. What are your concerns about making the repo public? For example:
   - people will use it in good faith but have nothing to cite
   - people will use it in bad faith / try to scoop us
   - I don't want to have my work-in-progress available for anyone to see (because it's embarrassing / the code's not ready yet) 
   - I don't want to have to support / maintain / stand by my work-in-progress (because it's unstable and I may change the code)

4. Once this repo is public, one possible setup is to follow [Gitflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). So, there will be a `master` branch that is stable, ready for users (people who aren't the developers) to use. Everything there will be fully documented, tested, and covered by the tutorials. This is the version that will live on PyPI and so be the easiest to install. Each new feature will live in a separate branch on the main repo and will be pulled into the `develop` branch when ready. We will periodically update the `master` branch from the `develop` branch, each time corresponding to a new release. This means all new features will be public, but will not be included in the main version of the repos that users will have, unless they go searching for it. Does this address any of your concerns from question 5?

5. Some of the features that will be added to plentopic will start as research code, and so the developer (i.e., a student or postdoc in the lab) may not want it to be public right away. There's no way to selectively make branches private, but you could fork the repo, make your fork private, and then open a pull request when you're ready to merge it back into the main repo. You would lose access to the various nice automated helpers (`readthedocs` to automatically build and update the documentation, `TravisCI` to automatically run all the tests) and thus would be responsible for running the tests and building the documentation yourself to make sure everything looks okay before opening the pull request. Depending on your settings, it may also make collaboration more difficult. But you will have a private repo that maintains its connections to the master version. Does this address any of your concerns from question 5?

Please add more questions!