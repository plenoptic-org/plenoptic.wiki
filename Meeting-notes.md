# June 26, 2020

- for `po.imshow`, want to enforce 4d tensors because everything else requires it
  - also, handle complex tensors correctly
  - and double-check our model outputs
  - add `po.pyrshow`, using Nikhil's `convert_pyrshow` function
  - there are three cases for `bchw`:
    - multi-batch, 1 channel: can do automatically
    - multi-batch, RGB channel: can do automatically (but add an option to override the assumption that 3 channels means RGB)
    - multi-batch, multi-channel: can't do automatically, user must specify either 1 channel (and all batches) or 1 batch (and all channels)
- need to decide, at a hgih leve, what we want in tutorials and example folders. i.e., what content needs to be covered. this is a good thign to cover in our spring
- Nikhil is almost done with his steerable pyramid notebook, will push by next week. then `tools_organizations` branch will be ready for merge
- Kate's weird kernel crash is back, though there's a workaround. she'll open an issue to keep track
- Kate will start bringing normalization and coarse-to-fine into Portilla-Simoncelli texture (and look into speed)
- Billy should move `generate_norm_stats` and `zscore_stats` into `tools/optim.py`, on the `abstractions` branch. They may be useful for other cases?
- Lyndon is continuing to work on the eigendistortion tutorial, should be ready by next week (then we can merge the `fix-autodiff` branch?)
- we should figure out and make explicit what we do with multiple channels (i.e., we treat each separately because we care about grayscale)
- during sprint: look into CoLab / BinderHub for running tutorials in browser. CoLab has cool features, but Lyndon and Billy are a bit leery of relying on Google
- Billy wants to show code can re-generate existing MAD competition examples, so should reach out to Zhou Wang about this

# July 17, 2020

- Billy should send Zhou Wang an email to see if he's comfortable sharing the MAD Competition results he sent
- Working through Nikhil's new notebook, the tutorial for steerable pyramid highlighting the differences between `plenoptic` and `pyrtools` implementations
  - spent a lot of time discussing relationship between downsampled and not-downsampled version, how to build tests for the new not-downsampled version. decided that the energy should be the same between them (relatively easy to check) and that if you sub-sample the not-downsampled version, the pyramid coefficients should be identical to the downsampled version in the pixel domain (no filtering required).
- discovered our python 3.7 build on Travis CI is broken, looks like it's a [matplotlib issue](https://github.com/matplotlib/matplotlib/issues/17951) that they're aware of and working on (and there's a work-around there)
- should probably move the models Pierre added to the `tools_organizations` branch to a new branch (and delete them from that branch) because they might need a bit more work
- pyramids are hard. we should add a link to [David's handout](https://www.cns.nyu.edu/~david/handouts/steerable.pdf) somewhere in our documentation.

Once we add those tests, fix Travis build, and move Pierre's stuff, then we can merge that branch -- should be ready in next week. Lyndon and Billy's branches aiming to also merge in the next two weeks, before the sprint.