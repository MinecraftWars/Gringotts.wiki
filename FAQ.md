### Can you add _feature_?

I' m currently only able and willing to do minimum maintenance on Gringotts. So if you want new features, please consider forking Gringotts and implementing them yourself. I will try to help you with any questions you have about the code. If you have a well done pull request (feature is tested and documented) I will happily merge it.

I *might* adapt Gringotts for Sponge API when there is a working implementation.

### Does Gringotts have multi-world support?
Not yet. But you can effectively disable it for some worlds with a combination of permissions. You will need a permission plugin with per-world permission support.

#### Disable Gringotts in a world 

Set the following permissions to `false` for that world:

* `gringotts.createvault`
* `gringotts.usevault`
* `gringotts.command`


### Can I rename the items to fit the currency name?
Not with vanilla Gringotts, but you can use a custom resource pack on your server, or an item renamer plugin.


## misc

* TODO