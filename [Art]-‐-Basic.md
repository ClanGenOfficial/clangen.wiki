# General
If you would like to contribute art to the project, we highly encourage you to join the discord in order to collaborate more directly with the team.  We have applications available for artists seeking to join the project as an Apprentice Developer.  If accepted, you would be able to seek direct guidance from other art contributors and senior contributors, as well as collaborate with coders if you do not have the coding knowledge to add your art to the project.  While you are very welcome to make a PR without being an established contributor or Apprentice Dev, please keep in mind that your PR will likely receive critique that must be taken into account before it is merged.  

Our priority when adding new art is to keep a consistent art style and quality level.  

# CLANGEN Spritework
The following guide covers the cat spirit, for more style guide see: [Style-Guide documentation](https://github.com/ClanGenOfficial/clangen/wiki/%5BArt%5D-%E2%80%90-Style-Guide)
## Style Guide
_(by anju)_

This is a guide for keeping the clangen sprites in a consistent style to the original artwork for it. This is about the cats (or any other animals that might want to be added in the same style) and not about any background or extra art.

Keeping accurate to the style may not be important in any mods created by fans, but it should be kept consistent in main game art when possible, or is highly favored to do so.

**All the cat sprites should fit a 50 x 50 pixel box.**

## Lineart
#TODO: add image

The lines should be kept at 1 px wide whenever possible. This means most of the free-hand strokes need to be cleaned up.

Like this:

#TODO: add image

Not like this:

#TODO: add image

_Exceptions should only be made in places like corners where erasing a pixel would change the shape in an odd way or make things unclear (often the ears or small accessories)._

Any lineart that goes inside the cat outline should be at **50% opacity** (the ear was an exception in one sprite). They should be used very sparingly- only in places where the shape/pose of the cat would look odd and unclear otherwise or to give the sprite depth, aka helping you see what is at the front and what is at the back. **Otherwise they should be left out.** Very small line extensions can be used inside the sprite if it looks good.

Examples;
#TODO: add image

_This apprentice doesn’t have any helper lines, because you can see from a glance that it is holding one front paw up and other legs down, and tail up. The raised paw can be interpreted from either side of the cat, but it doesn’t confuse the eye most times and thinking about perspective, the pose looks flat either way._

#TODO: add image

_This sprite uses helper lines because without them, the pose would look odd and confusing at first glance, and you couldn’t tell front legs from back legs. The helper lines also help show the depth of the sprite._

#TODO: add image

_Example of how said sprite would look without helper lines._

## Shape
The cat sprite proportions are not realistic, even the adults and elders have big and wide heads compared to real life cats. Kittens even moreso. They also have wide stubby legs and big eyes, and short bodies. This stylization makes it easier to give the cats more expressiveness and personality even at very small sizes.
No mouth visible unless it’s important for a specific pose, and a single pixel for a nose.

#TODO: add image

I’m sure you can see the difference ^^

**Tip:** It’s good to come up with poses where the cat has an interesting and clear silhouette. This is good for character design in general. You can also find guides online to help with cat body language, so you can get ideas on how to show expression & personality through small changes in the pose.

## Coloring & Pelts

#TODO: add image

Cat pelts are specific patterns on the cats that come in multiple colors.
I’ll be referring to the stripes and spots and other markings on those as “patterns” and the colors underneath the markings as “base color”.

Pattern shapes should be clearly defined, not smudgy or blendy, and the more subtle differences in the fur color are shown with gradients. Airbrush is very good for the gradients. There are exceptions, but clear pattern shapes are preferred, and often gradient colors soften the bluntness of the pattern shapes anyway.

Oftentimes the gradient on the pattern is in reality more dramatic than what you’d expect looking at them, so don’t be afraid to make yours properly visible as well. You can look at already existing pelts to see if yours is visible enough.

_Personally I use a pure black airbrush to make most of the pattern gradients. The result isn’t an actual black of course, because of the softness of the brush, it just darkens any color a good amount to be a visible change._

#TODO: add image

Kittens usually have very simplistic pattern shapes designs compared to others. This is to keep the ‘simple is cute’ look, but also so that their small size doesn’t make the patterns look too cluttered.

## Colors
**As of writing this, there are a total of 19 different pelt colors;**
WHITE, PALEGREY, SILVER, GREY, DARKGREY, GHOST, BLACK,
CREAM, PALEGINGER, GOLDEN, GINGER, DARKGINGER, SIENNA,
LIGHTBROWN, LILAC, BROWN, GOLDEN-BROWN, DARKBROWN and CHOCOLATE.

Every pelt type should be colored in all of those 19 colors. If any new colors are added in future, those colors are added to the existing pelts also.

While the colors can be quite straightforward with how they’re colored, there are some general rules as well as individual color quirks to a few of them that should be followed.

**General:**

#TODO: add image

Most pelts have a little gradient of lighter color on their chest, running all the way from the face to their front legs and bellies (on certain sprites).
You’ll want to keep this gradient a subtle and smooth transition onto the other color. As a tip, it’s also usually better to use a different hue color for the lighter area than the base color for more interesting look, such as using pale **yellow** on an **orange** or **brown** pelt.

#TODO: add image

_Here’s what you want to avoid - the gradient transition isn’t subtle or smooth enough, so it ends up looking more like a simple brushstroke than a gradient as intended. The lighter color is also the same hue as the base orange, so while it doesn’t look bad, it’s less vibrant than using a different hue would be._

**Individual Color Quirks:**

* All or most **GHOST** -colored pelts have lighter colored patterns than their base color. This is based on ghost tabbies in real life, that have black faces and extremities and lighter grays in their striped areas.
* While the base colors (excluding the pattern aka stripes and spots etc.) for most colors consist of two colors, (the base color and the lighter fur on the chest/face), **SILVER** and **GOLDEN** colored pelts as well as **all brown pelts** have a third color on their backs; A bit darker blueish gray on SILVER, a bit more reddish orange on GOLDEN, and different types of grays on the brown cats. You should try copying them from the existing pelts or draw your patterns on top of the single-colored pelts that already have them.


## White Patches
#TODO: add image

White patches are the patches of white that are combined with the base pelt colors. Please keep them separate from those pelt colors. The game has a function for generating tints for these patches that alter the hue and shade of them slightly, in 5 colors:
“none” (pure white), “offwhite”, “cream”, “darkcream”, “gray”, and “pink”.
You don’t need to worry about them. The white patches you design should just be a pure white color, the game will handle the rest of the color variation.

**When designing white patches for the cats, please use the pixel brush!** By this I don’t mean simply a brush that is the size of 1px, but a brush that will specifically only draw solid pixel-y squares with no soft edges, as seen in above images. There are some patches in the game that may not follow this advice, but it is highly recommended (and you may be asked to re-do your patches if they do not follow this advice).

Having semi-transparent parts in your white patches design is totally ok. However, to follow the style & to not look jarring, when you are using transparency for a gradient effect, please make these transparent parts into solid “waves” of white using the same pixel brush (with varying levels of opacity) instead of using other types of brushes to create gradients. This lets the spritework look more clean and deliberate.

**Shapes:**
When you draw out the shape of the patches, try to give them more depth by following the imagined shape of the cat! In this example, the patches on the first image **look very flat**, because they ignore the curve of the cat’s back and neck towards the camera and how that alters shapes. The second image shows the patches looking more natural because they **curve slightly according to how the cat’s 3D depth would be imagined.**