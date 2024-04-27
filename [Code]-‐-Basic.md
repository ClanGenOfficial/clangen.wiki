This will cover the basic information for code.

# Bug Reporting
## Form
This form will be used to create bug reports in the repo in the future.

**Type:** (only select one)
* UI - anything to do with the user interface. Maybe a button is not working, or the way some assets are formatted seems to be off.
* Sprite - an issue with the art in the game
* Code - general bugs related to how the game runs and responds to you. 
* Typo - misspellings or incorrect grammar - IMPORTANT: this type of "bugs" are collected here: https://github.com/ClanGenOfficial/clangen/issues/1818

**Describe the bug**
ex.: This bug implies that the cat is never ....

**Grade:** (only select one)
* Game-breaking - a bug that makes it impossible to play the game
* Dire - Still playable, but a major feature is broken
* Important - The bug has a large affect on the gameplay, but is not urgent
* Regular - A typical bug that should be seen to soon, but doesn’t necessarily break the game or inhibit the player
* Non-vital - This bug can easily be ignored and does not have a large impact on play
* Unimportant - This bug has little to no impact on play. 

**Reproduce**
Steps to reproduce the behavior:
1. Go to '...'
2. Click on '....'
3. Scroll down to '....'
4. See error

**Patrol ID + Outcome Print (if applicable):**

**Screenshots:**
If applicable, add screenshots to help explain your problem.

**Commit # or Game Version Number:**

**Additional context**
Add any other context about the issue here.

# Game Config
The [game config](https://github.com/ClanGenOfficial/clangen/blob/development/resources/game_config.json), found in resources/game_config.json, holds several developmental settings that are used within ClanGen. These settings are used to control chances of certain events happening, relationship values, patrol generation, and more.

**The first set of settings control relationship values.**

`"in_decrease_value":{
"low": 8,
"medium": 12,
"high": 16
}`

This sets the exact relationship value changes after interactions. Interactions, found in the relationships tab, can have a high, medium, or low effect on cats. These effects can be positive or negative.

`"max_interaction": 5`

This sets the max amount of interactions a cat can have each moon.

`"max_interaction_special": 8`

This sets the max amount of interactions a cat with a special role (leader, deputy, medicine cat, or mediator) can have each moon.

`"compatibility_effect": 5`

This sets the positive or negative effect that interactions will have on other cats based on their personalities. Some personalities are compatible with each other, some are neutral, some are not compatible. 

`"passive_influence_div": 1.5`

This setting helps set a buff for interactions that increases other values other than the main value. For example, if a cat has a positive romantic interaction with another cat, their platonic like and comfort levels will also increase, and their dislike will decrease. Increasing this setting's value will decrease the buff.

`"chance_for_neutral": 10`

This setting sets how high the chance is to make the interaction neutral instead of negative or positive. 1/chance
			
`"chance_of_special_group": 8`

Often when a group event is happening, only a special group is used, which is defined in group_types.json. 1/chance

`"chance_romantic_not_mate": 15`

This is the base chance of an romantic interaction with another cat, when a cat has a mate. 1/chance

# Coding in Content
## Camp Backgrounds
To make the camp backgrounds themselves, go to [this page](https://github.com/ClanGenOfficial/clangen/wiki/%5BArt%5D-%E2%80%90-Basic#camp-bgs). Style guide for camp backgrounds can be found [here](https://github.com/ClanGenOfficial/clangen/wiki/%5BArt%5D-%E2%80%90-Style-Guides#camp-bgs-style-guide).

The steps for adding a new camp background to the game go as following:
1. **Add the camp image files to the correct folders with the correct names**
2. **Creating and coding in a button to select said camp in clan creation screen**
3. **Adjusting cat sprite & button placements inside the camp, if needed**

Done! Let's go over those steps now.

### 1. Adding the images

If you've followed the previous guides for camp background making, you'll know how to name your image files for them. What's left is simply adding them to their correct folders.

Navigate to "resources/images/camp_bg", where each biome has their own folder. Go to whichever biome's folder that you have decided for your camp.
Then, simply add all of your camp image files to that folder.

**Note!** Be careful to not replace any existing camps with your own files. You can see what number your camp should have by looking at the file names in the folder.

![image](https://github.com/ClanGenOfficial/clangen/assets/54122046/36d58d49-ee01-493f-882c-f2af743aff60)

_In the image above, the highest number given for the existing camps is 3, so the number given for your camp would be 4._

### 2. Adding the Buttons

How to create the button images themselves will be touched up in the camp backgrounds guide linked above. You can add the completed button images to "resources/images/buttons". They should be named like this:

`[camp name]_camp.png`

`[camp name]_camp_hover.png`

`[camp name]_camp_unavailable.png`

Next, the button will be added into the code in two locations.

In "resources/theme/image_buttons.json", you can find the other biome & camp buttons by using Ctrl + F and looking for "biome". The camp buttons code will look something like this;

![image](https://github.com/ClanGenOfficial/clangen/assets/54122046/d5be8704-9d4a-4140-9371-504408b52c5d)

Find the last camp/biome button code like this and add your own after it.
Format:

```json
"#[your camp name]_tab": {
    "prototype": "#image_button",
    "images": {
        "normal_image": {
            "path": "resources/images/buttons/[your camp name]_camp.png"
        },
        "hovered_image": {
            "path": "resources/images/buttons/[your camp name]_hover.png"
        },
        "selected_image": {
            "path": "resources/images/buttons/[your camp name]_hover.png"
        },
        "disabled_image": {
            "path": "resources/images/buttons/[your camp name]_unavailable.png"
        }
    }
},
```

After that, we can go and add the button to the Make Clan Screen. Navigate to "scripts/screens/MakeClanScreen.py". You'll be editing the "refresh_selected_camp", "handle_choose_background_key" and "handle_choose_background" functions. Let's find "refresh_selected_camp" with Ctrl + F by searching for one of the existing camp names + "_tab". Like: `wasteland_tab`.

Each biome will have an if-statement like this:

![image](https://github.com/ClanGenOfficial/clangen/assets/54122046/7fc5a1f1-7b7a-4da5-a9ee-9569c5c2e8be)

Find which biome your camp belongs to, and add a new self.tab line of code below the last one. Format:

`self.tabs["tab#"] = UIImageButton(scale(pygame.Rect([position], [size])), "", object_id="#[your camp name]_tab", manager=MANAGER)`

The [position] and [size] should be replaced with (x,y) coordinates. **Size** is almost always the same: `(308, 60)`. The **position** has a couple of rules however. The x-position is usually a number near 170, but varies depending on how long the name of your camp is. For example, the "Grasslands" camp has a long name, so its x-position is 128. The "Cliff" camp however has a very short name, so the x-position is 222. Test out different lengths and see what fits for your camp. The y-position meanwhile should always be 70 pixels more than the last camp tab in your biome. If the last camp tab y-position is at 500, your y-position should be 570.

Let's next find the "handle_choose_background_key" function. You can find it by tapping Ctrl + F and searching "def handle_choose_background_key".

WIP

### 3. Adjusting Sprite & Button Placements inside Camp
This step is not mandatory; if the placements are not edited for the camp, they will be found in their default locations. You probably won't want that for a unique camp design, though.

WIP

## Accessories

## Attributes