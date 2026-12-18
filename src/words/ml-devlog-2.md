```css-glob
@import url('https://fonts.googleapis.com/css2?family=Roboto+Flex:opsz,slnt,wdth,wght,GRAD,XOPQ,XTRA,YOPQ,YTAS,YTDE,YTFI,YTLC,YTUC@8..144,-10..0,25..151,100..1000,-200..150,27..175,323..603,25..135,649..854,-305..-98,560..788,416..570,528..760&display=swap');

.fake-head {
    margin: 0 var(--basis-padding);

    div{
        max-width:var(--basis-min-width);
        margin: auto;
        background: repeating-linear-gradient(black, black 2px, rgba(255,255,255,.2) 2px, rgba(255,255,255,.2) 4px), linear-gradient(to bottom, rgba(255, 255, 255, 0.74) 0%, rgba(255, 255, 255, 0) 76.44%), #004FC6;
        background-blend-mode: color-dodge, color-dodge, normal;
        box-shadow: inset 0px -1px 4px 1px rgba(255, 255, 255, 0.6), 0 9px 16.9px #00000080, 0 0 0 1px rgba(0,0,0,.2);
        border-radius: 0 0 1em 1em;
        position:relative;
        padding:.5em 1em;
        
        img {
            height: 3rem;
            display:block;
        }
    }
}

```

```css
& {
    font-family: 'Roboto Flex';
    background: #d7d7d7;
    background: linear-gradient(to bottom, #fff, #d7d7d7 60rem) repeat-x top;
    padding-inline: 0;
}
h2 {
    line-height:1;
    font-weight: 600;
    font-stretch: 110%;
    font-variation-settings: 'GRAD' 0, 'XOPQ' 114, 'XTRA' 468, 'YOPQ' 60, 'YTAS' 750, 'YTDE' -203, 'YTFI' 738, 'YTLC' 440, 'YTUC' 712, 'slnt' 0;
    padding: 1rem;
    margin: calc(min(2rem, 5vw) * -1);
    margin-bottom:1rem;
    background: repeating-linear-gradient(black, black 2px, rgba(255,255,255,.2) 2px, rgba(255,255,255,.2) 4px), linear-gradient(to bottom, rgba(255, 255, 255, 0.74) 25%, rgba(255, 255, 255, 0) 100%), #ffe600;
    background-blend-mode: color-dodge, color-dodge, normal;
    color: #000;
    font-size:1.5rem;
    box-shadow: inset 0px 2px 2px 0 rgba(255, 255, 255, 0.77);
    text-align:center;
    text-shadow: 2px 2px 1px rgba(0,0,0,.125) ;
    border-bottom: 2px solid #E0A400;
    border-radius:1rem 1rem 0 0;
}

article-zone {
    background:#fff;
    padding: min(2rem, 5vw);
    margin-block: 4rem;
    border-radius:1rem;
    box-shadow: 0px 9px 16.9px rgba(0, 0, 0, 0.5), inset 0px 0px 0px 2px rgba(255, 255, 255, 0.7);
}

iframe {
    margin-inline: -1rem;
}

img, video {
    box-shadow: 0px 9px 16.9px rgba(0, 0, 0, 0.5), inset 0px 0px 0px 2px rgba(255, 255, 255, 0.7);
    border-radius:.5rem;
}

.article-heading {
    text-align:left;
    line-height:.8;
    padding: 1.5rem 1rem;
    margin-bottom:2rem;
    margin-top:0;
    border-radius: 1rem;
    background: #fff;
    background-blend-mode: color-dodge, color-dodge, normal;
    border: 1px solid #ddd;
    font-size:1.5rem;
    box-shadow: 0 .5rem 1rem #00000025;
    overflow:hidden;
    position: relative;

    &:before {
        content:'';
        background: #E0A400;
        height:4px;
        position:absolute;
        top:0;
        left:0;
        right:0
    }   

    h1 {
        margin-top:1rem;
        font-stretch: 110%;
        font-variation-settings: 'GRAD' 0, 'XOPQ' 114, 'XTRA' 468, 'YOPQ' 60, 'YTAS' 750, 'YTDE' -203, 'YTFI' 738, 'YTLC' 440, 'YTUC' 712, 'slnt' 0;
    }

    date {
        color: #E0A400;
        font-weight:800;
        border-bottom:1px solid #ddd;
        padding-bottom:.5rem;
    };
}


```

```hoist
<div class="fake-head"><div><img src="./pix/ml-devlog/zs.png"/></div></div>
```

```json
{
  "title": "Meteor Lake: Week 2",
  "desc": "Devlog!",
  "date": "1797624746"
}
```


Another Friday, another update!

This is one of these weeks where I could swear things were slow but there’s actually a _lot_ of goodness. where to even begin??

## Laser grids

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n4qibsgvp22y" data-bluesky-cid="bafyreibvckj3pq7mzajj7tmu3cultbbbpx6td2tsrkh6hbpfltgs4jdrbu" data-bluesky-embed-color-mode="system"><p lang="en">cool 12am idea: noise texture + screen uv + slight time-based offset gives you foggy lasers instead of too regular ones<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4qibsgvp22y?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4qibsgvp22y?ref_src=embed">December 15, 2026 at 10:20 PM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

A laser was one of the first ever scripted enemies in the game but it [went diagonally](https://bsky.app/profile/freezydorito.bsky.social/post/3msqc2p5ggk24) because I’m a bit of an idiot. Oh well. it’s pretty cool to look back now and see all the goodness I can cram in there with the benefit of experience.

I can’t recommend enough the noise screen texture for lasers btw! It adds a lot and since you don’t rely on the objects uv mapping at all it’s FREE.

Another cool thing I got going on this time is that this is all driven via a tool script. I can update values in real time in the editor and see how it’ll look as well as the area of impact.

<video src="./pix/ml-devlog/gd-beam.mp4" controls muted loop autoplay></video>

I still can’t wrap my head fully around tool scripts. For example, when i change something has it changed for real in the saved scene or every time. When it comes to dynamically adding children I’m fairly sure all children are editor-only unless you set an owner which is neat but feels like an anti pattern? Idk. Anyway, this all works neatly.

## Echoes and Godot 4.8
I got my shit together and upgraded to Godot 4.8, this is neat bc it supports TRAILS natively, the sword trails i got rn are super janky and i also want to use them for **Echoes**

Echoes are a collectible type that only shows up from your camera and its a bit tricky to nail a shot of. Think fairies from DK64. I originally just wanted to make them take a photo, number goes up. But all photo 'collectibles' are tied to dialogs internally so I could either:

- Refactor photos so they don't need a dialog (insane, more in this another week)
- Hack around it. Say, give them all the same empty dialog and bypass it
- Figure out a creative solution to give them a dialog

Aaaaand I ended up doing all 3 lol. Initially I though it may be cool to flesh out the world by showing you some conversations from other characters. The second I did that all this shit came together as I realized that means I can call them Echoes (that’s the game’s title!!)

Added dialogs, that was all fine but it was still lacking a little kapowie, you cant just take a regular photo and it says all this stuff, it’s weird, so i hooked some custom dialogs and scenes to all photos in that range. Tostada faints (it’s hilarious) and you get a little flashback music and everything. The code for this is super ugly SPECIALLY bc i do my memory management like a big girl so the camera unloads after taking a photo, which means while it can fire the first dialog fine, if I want a cutscene after that, the camera is already gone and it won't work. Fun stuff. 

If you are curious, the camera now uses its last breath of life to spawn an invisible `CameraPhoto` node or something (the exact name is not important) that handles all the post-photo-taking actions. Saving, dialogs, scenes, etc before removing itself from memory. 

It's actually funny, hilarious, to me, how the simple lazy solution (make up some dialog!) ended up being the hardest but the game is better for it!! I'm really getting into the mood of writing all these characters and it’s neat to see them talk to each other.

Funny story, the music for the scene is ripped straight from [You Should Consider Making a Burger EX](https://store.steampowered.com/app/5140030/You_Should_Consider_Making_a_Burger_EX/). it’s on sale. Buy it.

_No video bc that’s spoilers, you’ll have to wait for the demo._

## Gear screen
With the echoes sorted I moved focus to the gear screen. This was basically hacked together with some images and counters to give the illusion of it being real. Still is. But now there’s a cursor and stuff! 

To be more precise, the icons here are now 'proper' components that compose a button and a counter and receive focus. You can't see it in the tweet bc i posted too early but this lets me do nice stuff like zooming them on hover etc which I have and you should watch for if i pop this UI in further videos.

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n4uyd7mdws2t" data-bluesky-cid="bafyreigv5kynf7c5awdu3lr5xlgmrx5jonqt5sgd4utxpi5qxx5bubl4ve" data-bluesky-embed-color-mode="system"><p lang="en">did some menuing work on metty lakes to have item descriptions all wired up, yall cant comprehend how hard it is to pop a dialog on top of a menu but its looking legit #gamedev #indiegame<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4uyd7mdws2t?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4uyd7mdws2t?ref_src=embed">December 17, 2026 at 5:17 PM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

Not gonna lie, I find the UI aspects of the game the most tedious, most likely because thats sort of my day job but also because there’s so much to think about! You’d think there’s more in 3D but I’m not juggling with focus states across nested screens in there. In 3D i can just trap you in a room until the problem is solved.

Anyway, popping dialogs was a bit tricky with making sure your a press on the dialog didn’t end up also a pressing the screen under. Normally I just pause the game but this is already paused and you can’t double paused so I just manually freeze the screen before opening the dialog and unfreeze it after. Seems to work fine? 

Imma be real for a second. Sometimes I peek at [the code for Ocarina of Time](https://github.com/zeldaret/oot) to see how they did certain UI specifics like dungeon rooms and if _that_ got a 99 in metacritic I'm fine probably.

---

A lesson I learned the hard way on [Burger Game](https://store.steampowered.com/app/5140030/You_Should_Consider_Making_a_Burger_EX/) is that shaders are very expensive. That game has one per ui item i’ve or take and it freezes on boot lol. 

I’m getting better at reusing the same one across stuff. For example, the cursor has the same shader as the icons, i just manually set the rotation (You haven’t seen this yet) instead of basing it on time

<video src="./pix/ml-devlog/gd-ui-shadow.mp4" controls muted loop autoplay></video>


## Friday surprise

By Friday I had the UI at an alright point so instead of messing with it any further I started actually building Islas Verdes. Namely, the hub city of New Mimir. This only existed in my head and in a very rough GDD before but now it’s an untextured place you can walk around in.

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n4xl52byxk22" data-bluesky-cid="bafyreihguvedv2hezlbqq6jqqrozi4rqxygpsbov5hfsi2icl5kuxxe6au" data-bluesky-embed-color-mode="system"><p lang="en">you cant see it w the clarity im seeing it but i can can see it and its beautiful #indiegame #gamedev<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4xl52byxk22?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n4xl52byxk22?ref_src=embed">December 18, 2026 at 5:59 PM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

I’m VERY excited about this. After dungeon 1 you go back to your apartment so I’ve always needed to lock these areas in. It feels almost surreal to walk through them! I know you can’t see shit but as a rough idea, i want the old town to look like [this artwork](https://www.artstation.com/artwork/y4OB18) I made a while ago:

![](./pix/ml-devlog/chase.webp?as=webp)

It’s close to the desert so it makes sense. There’s a newer town that is more...airport adjacent so to say. If you are one of the 3 people reading this I’m planning to pull heavily from [Barcelona](https://architecture-history.org/architects/architects/BOFILL/OBJ/2010,%20Terminal%201%20at%20the%20Barcelona%20Airport,%20Barcelona,%20Spain.html) but what I remember that place being like, not any of this stuff in particular. Maybe I’m just accidentally aping the Citadel from Mass Effect, we’ll see.

## Coming up
Fuck if I know lol. Holidays are almost around and I have a big bug backlog to power through so next week may be slow for real.

My goal is to have a demo ready for Next Fest 2027 (dungeon 1 + limited overworld) leading to a full release in 2028. Things are looking alright for that, the demo content is nearly complete (given that I can cut as much of the overworld/story as I need) and the polish is slowly happening organically.

Stay tuned!
