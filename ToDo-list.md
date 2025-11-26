At the moment the website needs some serious work on its content, mainly with text but also with graphics. Here's a short list on things you can do:

### Text:
- Getting Started page, chapter 1, 2, 3, 4, 5
- HLM1-Modding page
- Places To Talk
- Lost And Found, section "how do I play lost entries"

Most texts are located in `texts.json`, which is in `src/assets/data/`. Simply put, it's a huge list of snippets, where you can add as much text and pictures as you want. The name of each snippet should be self-explanatory. Usually the texts structured like this:
- title
- first text
- image
- extra text

The image and extra text are a list, so you can add as many paragraphs and images as you want. If you want to add a paragraph without an image in-between, simply add a `""` instead of an image, which will leave a gap. You can add images into the `public/screenshots/` folder. Make sure they're in the correct subfolder for better organization.

Sites like `HLM1-Modding` and `Places To Talk` can be found in `src/views/` and can be modified as you see fit. The `.vue` files can be easily modified with HTML syntax. If you don't know how to write that, I suggest you to look up some guides or tutorials online. Try to keep the structure simple and ideally keep the structure similar to the already made sites.

### Graphics:
- tab icon (favicon.ico at public folder, 32x32)
- main page's logo (either in fancy colors or even as a GIF, if you're daring)
- header's logo (ideally something simpler)
- fitting icons for main page categories (300 x 300px)

You can add images into the `public/screenshots/` folder. Make sure they're in the correct subfolder for better organization. To wire them correctly into their respected elements, either look at the image URLs of the .json files at `src/assets/data/`, or at `src/views/Homeview.vue` for the main page's logo.

Since the site revolves around Hotline Miami, I recommend drawing them in pixel art first. If that doesn't work, regular digital art could work too. Feel free to send me a message for any questions or suggestions. 

### Lost & Found

You're always welcome to add lost entries at the "Lost & Found" section, be it for public access or in the wanted list. If you possess a lost entry, send the .zip file to the maintainer, ideally with as much information as possible. Screenshots are also welcome, ideally in a 16:9 aspect ratio.

Each individual entry can be added in `lfEntries.json` at `src/assets/data/`. The wanted list can be modified at `texts.json`, same directory.

### HLM-Likes

If you think there's a HLM-like game that could be added here, feel free to modify the `hlmLikes.json` file in `src/assets/data/`. Make sure the information is correct and always add the platforms the game can be played on (e.g. Steam, PS4, Xbox One).