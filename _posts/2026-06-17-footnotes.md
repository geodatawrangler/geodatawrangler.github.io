---
layout: post
title: "Using Foot Notes with Links in Gemini Files"
date: 2026-06-17
---
Because of the enforced simplicity of the Gemini protocol syntax,* I have found I want to use foot notes (or more pedantically typographical notes) to indicated where in my text the links I've provided below are most contextually relevant. This has been particularly useful when mirroring Wikipedia content in my Gemini capsule.

When browsing my files using Amfora,† I found it very convenient and sensible to use the numbers that precede each of the links in a file as the cue embedded in the text. However when I began using Lagrange‡ on my phone, I faced a problem. The presentation of the Gemini file is determined by the client, and Lagrange doesn't display numbers in front of each link.

So I decided I would use symbols found in the following set for that purpose. This is demonstrated in my mirrored excerpt of the Wikipedia article on Gosling Emacs.§ The first six symbols are documented as traditional in the Wikipedia article on typographic notes.‖ The remainder have more ad hoc use patterns.

Find "* Project Gemini FAQ" at _gemini://geminiprotocol.net/docs/faq.gmi_

[* Project Gemini FAQ](https://geminiprotocol.net/docs/faq.gmi)

[† Amfora](https://github.com/makew0rld/amfora)

Find "‡ Lagrange" at _gemini://skyjake.fi/lagrange/_

[‡ Lagrange](https://gmi.skyjake.fi/lagrange/)

§ Gosling Emacs - Distribution: find at: gemini://sdf.org/paulmccombs/gemlog/../mirror/gosling-crisis.gmi

[‖ Wikipedia article: Note, typography](https://en.wikipedia.org/wiki/Note_(typography))


```
Traditional Symbols                Extended Symbols          
==========================	   ==========================
Asterisk      	     	 *	   Number sign/Octothorpe   #
Dagger			 †	   Greek letter delta       Δ
Double dagger		 ‡	   Diamond-shaped lozenge   ◊
Section mark		 §	   Downward arrow           ↓
Parallel lines		 ‖	   Manicule                 ☞
Pilcrow	 		 ¶	   Apple command key symbol ⌘
				   ISO symbol for control   ⎈
```

## UPDATE: Do Not Use '*' if Your Foot Note Is Not a Link
Five months after I wrote this post, I realized there is something to be wary off here. In Gemtext a line that starts with a single asterisk followed by a space is the syntax for a list item. List items are rendered with a bullet. If you are using the asterisk to refer to a link, that doesn't present a problem because the line starts with an equals sign and closing angle bracket, and renders as expected. However if the note is simply some explanatory text, it doesn't render as I ignorantly expected. Rather it renders a bulleted list item. So skip using the asterisk as your note indicator when the note is not a link.

Updated 2026-11-27 - added new section to the end

© 2026 Paul McCombs 
This text is available under the Creative Commons Attribution-ShareAlike 4.0 License

[CC BY-SA 4.0](https://en.wikipedia.org/wiki/Wikipedia:Text_of_the_Creative_Commons_Attribution-ShareAlike_4.0_International_License)

*This post was originally published in Geminispace, an alternative to the modern web. You can learn more about it at [Gemini Quickstart](https://geminiquickst.art). You can read about my decision to use Gemini protocol in [Paul's Introduction to Geminispace](https://geodatawrangler.lazym8.com/blog/2026/05/30/introduction-to-geminispace). If you are already using a Gemini browser you can view my blog content at gemini://sdf.org/paulmccombs/ .*
