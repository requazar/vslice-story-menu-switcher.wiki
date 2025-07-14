Let's go over the basics of how to setup your custom menu using this API. You need to know a fair amount of V-Slice modding knowledge, so please check out the official FNF modding docs if you have not already. With that out of the way, let's begin!

# Registering your UI in a Capsule
This system works through objects called "Capsules." A Capsule takes your input(in the form of a json) and turns it into a clean little button that can be selected within the menu. However, to tell the API to look specifically for your capsule, you have to add it to the list of capsules to parse. We will be doing this with Polymod's merging function, which can be read about [here.](https://funkincrew.github.io/funkin-modding-docs/10-appending-and-merging-files/10-02-merging-files.html) Simply use merge to merge your capsule into the list of capsules! Now that your capsule has been added to the list,

TODO: FINISH