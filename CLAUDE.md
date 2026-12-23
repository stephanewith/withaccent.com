# withaccent.com

- What: a single full-screen page playing the WithAccent logo sting (original sting, tagline-free version). Stef's own brand, not client work.
- Video source: ~/Studio/videos/withaccent-sting (HyperFrames). Re-render there, then copy renders/withaccent-sting-notag.mp4 to media/sting.mp4 with `ffmpeg -i in.mp4 -c copy -movflags +faststart media/sting.mp4`, and refresh media/sting-start.jpg and sting-end.jpg.
- Brand: lime #cefa36, ink #1c232b. The page background follows the video's edge colour live (canvas sample), so there is no fixed palette here.
- Behaviour: autoplays muted (browser rule), holds on the logo, "Sound on" and "Replay" buttons; reduced motion shows the final frame with a Play button.
- Hosting: GitHub Pages, repo stephanewith/withaccent.com (public), custom domain via CNAME file. DNS at HostPapa (same account as stephanewith.com): apex A records to GitHub Pages, www CNAME to stephanewith.github.io. Change only the website records; never touch MX.
- The old HostPapa placeholder site can be dropped without a backup (Stef, 16 Dec 2026).
- Tone: minimal. Companion line if text is ever added: "Agentic AI, put to work".
- Share preview: og-image.png (1200x630) is a crop of media/sting-end.jpg. Regenerate it if the sting changes.
- _config.yml keeps this file off the live site; it was public at /CLAUDE.html until Dec 2026.
