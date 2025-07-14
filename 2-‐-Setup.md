Let's go over the basics of how to setup your custom menu using this API. You need to know a fair amount of V-Slice modding knowledge, so please check out the official FNF modding docs if you have not already. With that out of the way, let's begin!

# Registering your UI in a Capsule
This system works through objects called "Capsules." A Capsule takes your input(in the form of a json) and turns it into a clean little button that can be selected within the menu. However, to tell the API to look specifically for your capsule, you have to add it to the list of capsules to parse. We will be doing this with Polymod's merging function, which can be read about [here.](https://funkincrew.github.io/funkin-modding-docs/10-appending-and-merging-files/10-02-merging-files.html) We will be merging to the file located in `data/capsule_index.json`, so your _merge folder should look something like this:
`_merge/data/capsule_index.json`

***

The thing we are specifically merging is the file path to your capsule's data, relative to the data folder. It's recommended to simply open a folder inside data(not the _merge one!) called "capsules," drop your capsule data in there, and then specify the file path in the registry by merging "capsules/your-capsule-name.json"
Now you've (technically) got your capsule implemented and added. But if you press TAB in the Story Mode Menu... it doesn't show up! That's because your capsule has no data to read. So let's add some!