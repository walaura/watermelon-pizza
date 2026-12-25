```css-glob
@import url('https://fonts.googleapis.com/css2?family=Roboto+Flex:opsz,slnt,wdth,wght,GRAD,XOPQ,XTRA,YOPQ,YTAS,YTDE,YTFI,YTLC,YTUC@8..144,-10..0,25..151,100..1000,-200..150,27..175,323..603,25..135,649..854,-305..-98,560..788,416..570,528..760&display=swap');

.garl {
    display: flex;
    margin: auto;
    position: relative;
    max-width: 80vw;
    z-index: 2;
}

.fake-head {
    margin: 0 var(--basis-padding);
    z-index: 3;
    position:relative;
    div{
        max-width:var(--basis-min-width);
        margin: auto;
        background: repeating-linear-gradient(black, black 2px, rgba(255,255,255,.2) 2px, rgba(255,255,255,.2) 4px), linear-gradient(to bottom, rgba(255, 255, 255, 0.74) 0%, rgba(255, 255, 255, 0) 76.44%), #c6003f;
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
    background: repeating-linear-gradient(black, black 2px, rgba(255,255,255,.2) 2px, rgba(255,255,255,.2) 4px), linear-gradient(to bottom, rgba(255, 255, 255, 0.74) 25%, rgba(255, 255, 255, 0) 100%), #00e03c;
    background-blend-mode: color-dodge, color-dodge, normal;
    color: #94002f;
    font-size:1.5rem;
    box-shadow: inset 0px 2px 2px 0 rgba(255, 255, 255, 0.77);
    text-align:center;
    text-shadow: 2px 2px 1px rgba(0,0,0,.125) ;
    border-bottom: 2px solid #216521;
    border-radius:1rem 1rem 0 0;
}

article-zone {
    background:#fff;
    padding: min(2rem, 5vw);
    margin-block: 4rem;
    border-radius:1rem;
    box-shadow: 0px 9px 16.9px rgba(0, 0, 0, 0.5), inset 0px 0px 0px 2px rgba(255, 255, 255, 0.7);

}
article-zone[data-depth="2"] {
    margin-top: 1em;
    &:after {
      background: url(data-url:pix/ml-devlog/trees2.gif);
      display:block;
      margin:auto;
      margin-bottom: calc(-1 * min(2rem, 5vw));
      margin-top: calc(1 * min(2rem, 5vw));
      background-repeat: no-repeat;
      background-size: contain;
      background-position: center bottom;
      height:4rem;
      content: ''      
    }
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
    background: #e8f1e4;
    background-blend-mode: color-dodge, color-dodge, normal;
    border: 1px solid #ddd;
    font-size:1.5rem;
    box-shadow: 0 .5rem 1rem #00000025;
    overflow:hidden;
    position: relative;

    &:before {
        content:'';
        background: #0a8b2c;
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
        color: #0a8b2c;
        font-weight:800;
        border-bottom:1px solid rgba(0,0,0,.1);
        padding-bottom:.5rem;
    };
}


```

```hoist
<div class="fake-head"><div><img src="./pix/ml-devlog/zs.png"/></div></div>
<img src="./pix/ml-devlog/xmas.gif" class='garl'/>
```

```json
{
  "title": "Meteor Lake: Week 3",
  "desc": "Merry Xmas",
  "date": "1798231933"
}
```

<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n5ighui4tc2a" data-bluesky-cid="bafyreigbew4a5ahkqwmbcjf4ap3ykuzo6s4sbbelwnwpnjz7bemkhrv2eu" data-bluesky-embed-color-mode="system"><p lang="en">merry christmas!<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n5ighui4tc2a?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n5ighui4tc2a?ref_src=embed">December 25, 2026 at 10:51 AM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>
   
Merry xmas. hungover. slow week this one, did a lot of behind the scenes work tho!  
  
## Dialog imports  
  
A couple months ago I wrote my og dialog system. (it was a bad idea and there’s plenty of great systems but there’s no fun in that) At the time I wasn’t super confident in my Godot chops so I built much of the transformation process in typescript, took a bunch of markdown files, turned them into a sensible JSON, then imported that into Godot.  
  
This is a really dumb way to go about this I can’t stress this enough.  
  
Over time the system grew and now I also use this for photos and map data and in general anything structured, it’s become quite handy to have but it’s still nasty to have to bail out to a typescript console to import it  
  
I’m a little bit more fluent with gdscript now so i wanted to see if i could get rid of the dependency. I could! I now make a little AST that I can turn into the different types of stuff i need.   

![](./pix/ml-devlog/diag-gd.png?as=webp)
  
Neat stuff: Way less indirection, I now have a button built into the editor to compile the dialogs, and I had a chance to standardize the markdown syntaxes to support some stuff i had wanted for a while (like subtitles in menus)  
  
Not neat stuff: I MUST use the button in the editor bc while I can call this from the command line, saving files in there loses the UIDs which causes a 1 line change on every single dialog file and there’s like 200 of em. The button freezes the editor a little bc I didn’t make it threaded which may be an easy solution but I’m not in a hurry to fix  
  
Kinda neat stuff: I took the time to set up a separate vsc profile for just the text folder with a white theme and less noisy codey stuff. Very writer-y  

![](./pix/ml-devlog/code-writer.png?as=webp)
  
## UI  
  
Got new buttons!  
  
<blockquote class="bluesky-embed" data-bluesky-uri="at://did:plc:7zxb4jzotsbgdppi52ikz3ur/app.bsky.feed.post/3n5dxdselbc2j" data-bluesky-cid="bafyreifqnj432swmiwkl2pu3ml54on2ffhbpmkm55pkqv247yqq6wxkfay" data-bluesky-embed-color-mode="system"><p lang="en">new buttons!! its a mess of nested shaders and textures but it was so worth it to have uhh slightly neater menus #gamedev<br><br><a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n5dxdselbc2j?ref_src=embed">[image or embed]</a></p>&mdash; laura (<a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur?ref_src=embed">@freezydorito.bsky.social</a>) <a href="https://bsky.app/profile/did:plc:7zxb4jzotsbgdppi52ikz3ur/post/3n5dxdselbc2j?ref_src=embed">December 23, 2026 at 4:10 PM</a></blockquote><script async src="https://embed.bsky.app/static/embed.js" charset="utf-8"></script>

The button shapes are 9 patches and I then draw a shader over them for the scrolling bg and pulsating stuff. And there’s a tween for the hover and in general they look neat!! They are also made entirely in code so i don’t need to import a scene to use them, in fact I can swap any regular button for these and it’ll work (in theory!) 

![](./pix/ml-devlog/btn.png?as=webp)
  
This also sets me up well to recolor them on the tablets if the dialog calls for it. 
  
And speaking of color, I’m not really sure why yellow but..it works? Didn’t think a lot about it and maybe that’s the secret. It feels right, I like that the game is building a visual identity on its own bc its less decisions to make.
  
## Assets  
  
Oh this was GOOD  
  
I finally got two sets of vertex colors working and now I can blend textures. This is awesome and in fact I [released the damn thing on itch](https://walaura.itch.io/vertex-colors-texture-blending-in-godot) bc everybody deserves easy access to it.  
  
What’s not on itch, because it’s super specific is my hella cool asset import script. Meteor Lake aims for a PS1/PS2 look so i use a custom smaller material that’s just albedo and some cool stuff like the aforementioned color mixing, being able to recolor a texture, stuff like that.   

![](./pix/ml-devlog/code-shader.png?as=webp)

By default godot just maps your glb exported materials to the standard shader and dupes the texture. Not good! In Godot 4.7 i could also never get godot to reuse materials across objects without overriding them so I’ve slowly built my own custom shader matching logic that makes it so materials with the same name get reused (duh) but also, any material named like a texture (i just check if it ends on .png lol) already gets that texture attached, no duplication.  

  
Finally, they all show up in a little picker in my asset so I can tweak them without having to dig into the children. Thsi has been a huge timesaver and also removed a lot of my lazyness to create new assets bc wow at first it was so annoying, you’ll be done in blender and theres still 12 buttons to click in godot 4 per material just to get it right.  
  
## Dungeon 1 progress  
  
To try out my new blending and dialogs I wrote out some more dungeon 1 lore and fleshed out the encounters. It’s very near to asset complete now. Check out the rust here!!! Blended.

![](./pix/ml-devlog/ml-rust.png?as=webp)


And now look at Zia’s little hat for the tourist info sign. Cute!
  
![](./pix/ml-devlog/zia-hat.png?as=webp)

## Bye!!!  
  
That’s it for this week, see you next year lol. Decor courtesy of [Pixel Safari](https://pixelsafari.neocities.org/dividers/)