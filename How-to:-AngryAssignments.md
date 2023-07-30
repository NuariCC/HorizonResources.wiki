## Installation

1. Download the latest release of [HorizonResource](https://github.com/NuariCC/HorizonResources/releases/latest).
2. Unzip the downloaded archive and navigate to `HorizonResources/Addons`.
3. Copy the `AngryAssignments` folder into `<your WoW folder>/Interface/Addons`.


## Pages Setup

> :information_source: You don't need to setup pages if you are not a raid leader or assistant. You will get them automatically when a raid leader shares them with you before bosses.

#### If you want to use only some of the predefined pages

1. Open the AngryAssignments in-game (by typing `/aa`) and click *Toggle Window*.
2. Click the *Add* button in bottom-left corner of the window and type in the name of the page.
3. Copy&Paste the selected page content from `HorizonResources/AA_pages/<path to the page>` to the in-game page window and click the *Accept* button.
4. Repeat from step 2 for each page you want to use.

#### If you want to get all of the pages and the default configuration
> :warning: This approach will overwrite your current AA configuration, if there is any. Use with care and always backup your AA configuration!

1. Navigate to `HorizonResources/AA_pages/`.
2. Copy the `AngryAssignments.lua` file to `<your WoW folder>/WTF/Account/<Account name>/SavedVariables`.


## Configuration

The default addon configuration might not be suitable for your particular UI, resolution or screen size. This section should cover the basic configuration options and troubleshooting.

### Wait, how does the addon work actually?
There are three main components to AA. The first one is **Interface** which contains configuration options and allows you to access the two other components: **Window** and **Display**.

![AA_interface](https://github.com/NuariCC/HorizonResources/assets/120322864/7509778f-275c-463e-b5a7-2a2b176a98ce)

You can access the **Window** through the **Interface** (*Toggle Window* button). Unless you're raid leading/assisting or in charge of customizing the pages, you won't really need to interact with the **Window** a lot.

![AA_window](https://github.com/NuariCC/HorizonResources/assets/120322864/f2df9ad6-0609-490a-aa77-c8b71825385f)

The **Display** will be the most important component to you. This is where the pages will be displayed (in a nice, human-readable form with colors and icons) during the raids and as such, the **Display** will likely need some adjusting to fit your UI or screen size. When you first use the addon, the **Display** won't be visible to you, as there is no content to be shown. If you want to configure the **Display**, you need to have some page that can be displayed first. You can either:

1. Use an arbitrary page you have available - this will be possible only if someone has already shared some page with you, most likely during one of our raids.
2. Use one of our predefined pages available in the [HorizonResources](https://github.com/NuariCC/HorizonResources/tree/main/AA_pages) (see the [Pages Setup](#if-you-want-to-use-only-some-of-the-pre-defined-pages) )
3. Create a brand new page with some custom content.

When you obtain a page by one of the outlined steps, you can then select the page in the **Window** component and click the *Send and Display* button in the lower-right corner. This particular screenshot shows our version of a Magtheridon AA page which you can get at [this link](https://github.com/NuariCC/HorizonResources/blob/main/AA_pages/Magtheridon/Magtheridon%20N.txt).

![AA_display](https://github.com/NuariCC/HorizonResources/assets/120322864/9afcd12f-7540-4932-9e24-234373b615bd)

### Help! My Display looks different and is too small/large/cluttered/...

This is the part where you need to configure the **Display** to suit your needs. There are multiple configuration options in the **Interface** at your disposal.

#### Font settings

You can change the font size if the text in the **Display** is too big or too small for you. Also, you can change the font itself or the default color if that's something you'd prefer.

![AA_fonts](https://github.com/NuariCC/HorizonResources/assets/120322864/8dbc5f85-8ce6-425b-8e2c-e0075e80861a)

#### Backdrop

Is it hard to read the displayed page because the text is barely visible due to the game background? Enable *backdrop* and set its color and opacity to what fits you the best.

> :information_source: Note that the *Scale* option you see in the screenshot below modifies the **Window** and not the **Display**! The **Display** vertical scale is computed automatically based on your font size and the page content.

![AA_backdrop](https://github.com/NuariCC/HorizonResources/assets/120322864/0741a100-f6a8-4d91-8c7e-334e15912540)

As an illustration, the following table shows the difference between **Display** with and without a backdrop.

With backdrop             |  Without backdrop
:-------------------------:|:-------------------------:
![AA_backdrop_on](https://github.com/NuariCC/HorizonResources/assets/120322864/a746d5e7-40ce-4b1c-bc78-fd4becfd2dce)  |  ![AA_backdrop_off](https://github.com/NuariCC/HorizonResources/assets/120322864/8e705375-39f5-43b1-9a67-769d59f43ef8)

#### Display width

If the **Display** width is not to your liking (typically noticeable by line-breaks happening too soon or too late), you can change it! Click the *Toggle Lock* button in the **Interface** component until you see a configuration bar at the top (or bottom) of your **Display**. Here you can find an icon that allows you to change the width of the **Display**.

![AA_width](https://github.com/NuariCC/HorizonResources/assets/120322864/528c0055-c02f-4654-b7fa-b702dea4d7b3)

#### Display direction

By default, the displayed page will be top-anchored at the configuration bar and grow downwards. If you want the page to be instead bottom-anchored and grow upwards, click the icon for changing the growth direction. Also, notice the lock icon right next to the direction arrow - this allows you to quickly lock the **Display**.

![AA_direction](https://github.com/NuariCC/HorizonResources/assets/120322864/5eeeb897-91b1-49e3-b1e0-e8ee0aba622c)

### The Display is annoying during boss fights

Oh yes, this is especially annoying if you have no assignments and you know the fight in and out. Luckily, the addon has a solution for this problem too: *keybinds*. You can set your own AA-related keybinds directly in the in-game keybinds menu. The most useful keybind for everyone is the *Toggle Display* that allows you to quickly show or hide the **Display** component whenever you need to (e.g., when the boss phase changes and you need to double check your assignments). For raid leaders and assistants that are in charge of AA during the raids, I'd recommend keybinding the *Toggle Window* and *Output Assignments to Chat* as well.

![AA_keybinds](https://github.com/NuariCC/HorizonResources/assets/120322864/2c9a86cc-1dac-45b0-8d16-14eb4147fe6f)

