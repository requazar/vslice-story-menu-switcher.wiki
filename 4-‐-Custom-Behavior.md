To create custom behavior, we first need to make a script file. While you can put this wherever you want inside your root directory, it's recommended to put it inside scripts/objects for organization. Inside the script file, there are a couple things you need to do before you write in your custom behavior:
1. Copy and paste the code from `SelectMenuCapsuleObject.hxc` into your file.
2. Change the name of your class from `SelectMenuCapsuleObject` to the name you have chosen. Please make sure the name of the file and the name of the class match.
3. Scroll down to the custom behavior functions. They are blank functions and self-explanatory.
4. Once you have added your custom behavior, go back to the json file for your capsule.
5. If you have not done so already, add a `script` field to your json. It should be a string containing the name of your class.