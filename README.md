# Custom Scenic viewer
This is a small website that I created to create custom unique wallpapers. They are not created by AI but instead by procedural generation, so basically I split the frame into parts and made the code generate structures, mountains, hills, etc.They are generated in layers so each one is unique on it's own.This has been one of my favourite projects in a while as I got to create these look looking scenaries, I hope you enjoy them just as well, also if you wanna switch the scenic view, just refreash. Refreshing gives new views they are chosen at random and most of the scenes are animed, some are subtle some are not.If you want specific scenic views, I've given some tag below add them with the hashtag in the link (for example https://myxghty.github.io/wallpaper/wallpaper.html#citynight ) to get only those.

## Why I made it

I've always been really fond of nature. I used to go outside, take a deep
breath, and draw what I saw. Now I got the opportunity to modernise those
scenes and turn them into wallpapers.

I wanted my desktop to feel like that moment outside, not just a still
picture. So every scene has something small moving. It's calm enough that it doesn't
distract me while I work.

## What's in it

22 scenes, and every one has something moving. Refresh for a random scene and layout.

| Scene | Tag |
|---|---|
| Layered mountains | `#mountains` |
| Mirror lake | `#lake` |
| Desert dunes | `#dunes` |
| Ocean horizon | `#ocean` |
| Tea hills | `#tea` |
| River valley | `#river` |
| Sunny forest | `#forest` |
| Pine forest in fog | `#pines` |
| Snowy forest | `#snow` |
| Autumn forest | `#autumn` |
| Night valley | `#night` |
| Dark forest at night | `#darkforest` |
| Lake under the moon | `#nightlake` |
| Desert under the stars | `#desertnight` |
| Northern lights | `#aurora` |
| River at night | `#rivernight` |
| City at dusk | `#city` |
| City lights by the river | `#citynight` |
| Rainy city night | `#cityrain` |
| Snowy city evening | `#citysnow` |
| Bridge at sunset | `#bridge` |
| Foggy city morning | `#cityfog` |


## How it works

Every scene is drawn with code
on an HTML canvas, using only shapes, gradients and a bit of maths.

**Layers, like a painting.** Each scene is painted back to front -sky
first, then the sun or moon, then the far mountains, then the closer
ones-. Things painted later cover things painted earlier, so the
mountains naturally hide part of the sun. Each closer layer is darker,
which gives the feeling of depth.

**Randomness that looks natural.** Mountain and hill shapes come from
noise, smooth random values added together at different sizes. Big
waves make the overall shape and small ones add the bumps. Trees are
placed along those hill lines, so they always stand on the ground.

**A new view every time.** All the random choices come from one
starting number called a seed. A new seed means new mountains, trees
and buildings. Refreshing the page or pressing N picks a new seed,
and C keeps the same view but changes the colours.

**Only small things move.** The still parts of a scene are drawn once
and saved. Every frame, only the moving details are redrawn on top:
snow, rain, fireflies, birds, ripples, fog, stars and the northern
lights. That keeps it light enough to run as a wallpaper all day.

**Everything scales.** Positions are worked out as fractions of the
screen (like "70% across, 20% down") instead of fixed pixels, so it
fits any screen size.

## What I found to be difficult

So when i first started to make this i never really made it a scenic view I tried to make it just shapes, that didn't work and then i tried blobs. When i was trying the blobs, making them move, collide and deform and the physics were too much for me, I wasn't able to process all of that so i went out took a breather and that's how I got the idae to create this. Even this wasn't my first attempt, making the mountains be in line making sure everything was to scale and was not out of their grid really had me sweating and finally after all the hard work i'm proud to present this as my work

## How to use it

go to https://myxghty.github.io/wallpaper/wallpaper.html
and refresh for new ones or press 'N' and if need hover mouse on the right bottom corner to get a small menu that showcases all the tags, change the colours and scene as your heart desires. I've also included a save still for when the wallpaper looks just a bit too good to not be saved :)

## How I used AI

I used AI to help me with randomisation and creation of some parts as I found them to be very difficult and also some maths( a lotta math ).

## Made by

Shesanth · [GitHub](https://github.com/myxghty)
