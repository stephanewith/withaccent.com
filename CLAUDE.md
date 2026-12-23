# withaccent.com

- What: a single full-screen page playing the WithAccent logo sting, drawn live in HTML and SVG (tagline-free version). Stef's own brand, not client work.
- The animation lives in index.html: the markup is the finished logo, and `draw(t)` is the whole film as one function of time (about 5 seconds). Timings are the constants at the top of the script. In the browser console, `withAccent.seek(1.5)` stops it at any moment.
- It was rebuilt in December 2026 from the original film, ~/Studio/videos/withaccent-sting (HyperFrames), which is still the version for LinkedIn and video intros. Two deliberate differences: no pink and blue flicker, and the accent lands last (the lime pen that writes the name leaps up and becomes it).
- Sound: media/sting.mp3, mixed from the film's own effects, with the tick and glint moved to the accent's landing at 3.4 s. If LAND changes, the sound has to be remixed. It plays through Web Audio and joins wherever the picture is. The picture must never wait for, or be corrected by, the sound: that froze the animation on iPhone when the sound button was tapped (fixed 23 Dec 2026).
- media/sting.mp4 and sting-start.jpg are the old film; the page no longer uses them.
- Brand: lime #cefa36, ink #1c232b. Night #0a0d11, day #f4f6f2.
- Behaviour: plays silently on arrival (browser rule), holds on the logo, "Sound on" and "Replay" buttons; reduced motion shows the finished logo with a Play button; without JavaScript the finished logo shows.
- Hosting: GitHub Pages, repo stephanewith/withaccent.com (public), custom domain via CNAME file. DNS at HostPapa (same account as stephanewith.com): apex A records to GitHub Pages, www CNAME to stephanewith.github.io. Change only the website records; never touch MX.
- The old HostPapa placeholder site can be dropped without a backup (Stef, 16 Dec 2026).
- Tone: minimal. Companion line if text is ever added: "Agentic AI, put to work".
- Share preview: og-image.png (1200x630) is a crop of media/sting-end.jpg. Regenerate it if the sting changes.
- _config.yml keeps this file off the live site; it was public at /CLAUDE.html until Dec 2026.
