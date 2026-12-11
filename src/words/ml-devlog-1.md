```css-glob
@import url('https://fonts.googleapis.com/css2?family=Roboto+Flex:opsz,slnt,wdth,wght,GRAD,XOPQ,XTRA,YOPQ,YTAS,YTDE,YTFI,YTLC,YTUC@8..144,-10..0,25..151,100..1000,-200..150,27..175,323..603,25..135,649..854,-305..-98,560..788,416..570,528..760&display=swap');
```

```css
& {
    font-family: 'Roboto Flex';
    background: #d7d7d7;
}
h2 {
    line-height:1;
    font-weight: 600;
    font-stretch: 110%;
    font-variation-settings: 'GRAD' 0, 'XOPQ' 114, 'XTRA' 468, 'YOPQ' 60, 'YTAS' 750, 'YTDE' -203, 'YTFI' 738, 'YTLC' 440, 'YTUC' 712, 'slnt' 0;
    padding: 1vw;
    margin: -2vw;
    margin-bottom:1vw;
    background: url(data-url:pix/echoes-from-meteor-lake/bg1.png?as=webp);
    background-size:cover;
    color: #000;
    font-size:1.5em;
    text-align:center;
    text-shadow: 2px 2px 1px rgba(0,0,0,.125) ;
    border-bottom: 2px solid #E0A400;
    border-radius:1rem 1rem 0 0;
}

article-zone {
    background:#fff;
    padding: 2vw;
    margin-block: 4vw;
    border-radius:1rem;
    box-shadow: 0px 9px 16.9px rgba(0, 0, 0, 0.5), inset 0px 0px 0px 2px rgba(255, 255, 255, 0.7);
}

img, video {
    box-shadow: 0px 9px 16.9px rgba(0, 0, 0, 0.5), inset 0px 0px 0px 2px rgba(255, 255, 255, 0.7);
    border-radius:.5rem;
}

.article-heading {
    text-align:center;
    line-height:.8;
    h1 {
        margin-top:.5em;
        font-stretch: 110%;
        font-variation-settings: 'GRAD' 0, 'XOPQ' 114, 'XTRA' 468, 'YOPQ' 60, 'YTAS' 750, 'YTDE' -203, 'YTFI' 738, 'YTLC' 440, 'YTUC' 712, 'slnt' 0;
    }
}

```

```json
{
  "title": "Meteor Lake: Week whatever this is",
  "desc": "Starting a devlog",
  "date": "1797011392"
}
```

No clue how long this will last but now that [Meteor Lake](/words/meteor-lake) is starting to _feel_ like a full time job I'm trying to get into a more structured pace. Weekends, hours, all that fun stuff. I have separately also wanted to do devlogs for a while and well, why not make this a Friday tradition right?

let me know on bsky if you are enjoying or even reading these! I plan to do them regardless but hey it's nice to feel seen.

## Lookback
I'm working on the water treatment plant dungeon. Started the week with a little pipe down to the boss room that had some lore in it and ended the week with a pretty decently put together sequence. You have already seen the polished one so let's reminisce about how bad things looked early

![](./pix/ml-devlog/salem-before.png?as=webp)
![](./pix/ml-devlog/salem-after.png?as=webp)

I'm figuring all this stuff up as i got so I'm not totally happy with the art but like there's been an improvement here and nobody can take that away from me lol.

On more boring stuff well it's actually been a really bad week for _development_ all I worked on was mostly art and level scripting tho, I wanna post some godot tidbit every week so I'm gonna milk the only one i got

## Moving bones
<video src="./pix/ml-devlog/looky.mp4" controls muted loop autoplay></video>

I got some scenes where it would be highly beneficial for this dumb cat to look at things. No concrete list, just generally a good thing to have. this sounded _insanely_ complicated so until yesterday I had a hardcoded animation where she looked back. Works great, you should do that.

While I was redoing some of tostada's mesh yesterday I noticed the animation was missing, and worse it had been missing for a while and i just didnt notice. Rewinding backups is a pain if it was even ever saved to the blend file (more on asset management another week!) so I figured i may as well look into doing this properly.

**Idea #1** was to rawdog it the blender way. make a new ik bone that i can use to control the head, set it up so the head adds whatever its normal motion is to whatever is on the controller, move it via godot. Turns out you can't export any of that shit so it's good i tried before getting too deep.

**Idea #2** was to move the bone directly in godot. And you can do this! `Skeleton3D.set_bone_pose` [exists](https://docs.godotengine.org/en/stable/classes/class_skeleton3d.html#class-skeleton3d-method-set-bone-pose). Sadly, because just like many other 3D skeletons you know tostada is animated, moving the bone directly just fights that and best you can do is a jittery mess.

Almost there tho! There's a [SkeletonModifier3D](https://godotengine.org/article/design-of-the-skeleton-modifier-3d/) thing that does...exactly what I wanted. And the tutorial I linked literally has a look_at example. of course the example didn't work but I was almost there, I could make her bop!

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n4f3ydgodk2o" data-bluesky-cid="bafyreia42mjjm76jwuk4gp5lbabfawky6uqvnbdkduigbtltuk4zf7eu5e" data-bluesky-embed-color-mode="system"><p lang="en">meteorEngine (tm) 2.1 is now capable of delivering the character emotion we as creators only once dreamed of #gamedev<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4f3ydgodk2o?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4f3ydgodk2o?ref_src=embed">December 11, 2026 at 9:40 AM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

With this set up there was only the small matter of figuring out which quaternion to rotate her head to relative to her body position and whatever object i wanted to check out and...no screw that. I gave my vector math a fair try, got nowhere and instead went more uh traditional. 

You shouldn't do this, and if a web search got you here decades in the future sorry for the recipe page codedness of all this, buy my game and get out, you can do better.

First, I don't care about looking up or down. That's fine, if i ever do it's the same approach on one more axis, so suddenly all this complicated 3d vector math goes down to 1 angle. namely what is the difference between the angle protruding from tostadas torso and the angle protruding from tostada to whatever she's looking at.

![](./pix/ml-devlog/diag-angle.png?as=webp)

```
var direction := _tostada.global_position.direction_to(target)
var facing := _tostada.get_facing_towards() # this is custom but it's the basis for the mesh
var angle_facing := atan2(-facing.x, -facing.z)
var angle_direction := atan2(-direction.x, -direction.z)
var final_rota := angle_facing - angle_direction

## this is a dodgy way of clamping it but it works lol
if final_rota < -PI:
    final_rota = (TAU + final_rota)
```

This works...great? Looking now I'm probably adding unnecessary steps to what feels like a dot product but hey I banged my head long enough against this trying to do it right, got nowhere and now it works so uh go me.

You may have noticed but I'm also clamping down the total rotation so she won't go full exorcist and that's fairly trivial too just needs to be done. I actually dig that a lot about gamedev. When its not frigging algebra it's really just a collection of small touches here and there that add up toa lot, reminds me of the peak days of Flash websites.

## That's all

Stay tuned next week for...idk. maybe I'll tell you about my asset pipeline, it's awful but getting better! 

Thanks for the read.