## Building with Github Actions
To build your own uYouEnhanced IPA, follow these steps:

1. Find a Decrypted YouTube IPA on your own, as I cannot provide it due to the following dmca from Google. https://enterprise.githubsupport.com/attachments/token/1u4kyYJnjA8HZTPMXOGBhRk4Q/?name=2024-03-06-google.rtf

2. Fork this repository, go to Repository Settings > Actions, enable Read and Write permissions, and go to Actions that can be seen in your forked uYouEnhanced repository. Click on `Build and Release uYouEnhanced`, and then add direct download link of your decrypted YouTube IPA in the text box of `The direct URL to the decrypted YouTube ipa ` and then after that you should now trigger `Run Workflow` and it will start compiling uYouEnhanced onto the ipa.

**Error Code 9:** this error most likely means that the ipa failed/refused to download when building **uYouEnhanced** like for example this site `drive.google.com` will most likely give you that error.
**How to fix:** I recommend using a different site to store IPA files in, for example. `Dropbox`, `Archive` & etc. they actually download the IPAs better compared to Google Drive.

3. After it’s done compiling you should be able to find your built uYouEnhanced IPA as a draft in **github.com/YOUR_USERNAME/uYouEnhanced/Releases**, please remember to remove it later on or keep it as a draft in your repository to comply with the DMCA from Google. Also, Sharing the IPA publicly is prohibited and may result in your forked repository into being deactivated.

If you plan on creating another ipa, please redo the following steps above. Please don’t `Rerun` any actions. It will most likely be the **EXACT SAME** ipa file which won’t contain nothing new if you thought it would include the new commits/changes.

4. **(OPTIONAL)** For adding Custom Submodules, go to update-submodules.txt that’s located in the `Sources` folder of this repository, then get the code for adding submodules, add it to update-submodules.yml, modify it with the code you copied, and then you have to add the submodule’s name on a new .Dylib in the Makefile.

## Respect Intellectual Property - **(IMPORTANT)**

Publishing or sharing the `.IPA` files, including those that are generated as artifacts whenever the tweak is built in step 3, is strictly prohibited. This is to protect the intellectual property rights of Google and avoid potential copyright infringement issues or DMCA’s in the future. The uYouEnhanced IPA should only be used for personal purposes or uses only and not distributed publicly. Thank you for understanding and hope anyone sees this comply with this.

Hope this helps with building your uYouEnhanced IPA!