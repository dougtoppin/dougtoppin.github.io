---
layout: post
title: "Sight and Sound, a lesson re-learned about checking AI work"
date: 2026-12-26
---
Here's a lesson learned, or really re-learned, about working with AI.

I have been using Claude for my Sight and Sound project, the device that turns the activity at our bird feeder into music. The work has covered software, hardware design, and 3D models for the enclosures. For the most part it has gone very well.

Then a design mistake slipped into the enclosure models. In both the Raspberry Pi 3B and Pi Zero 2 W versions, the board was placed right up against one wall to make room for the USB power cable. The camera opening, though, is in the center of the end of the enclosure. With the Pi pushed off to one side, the camera ribbon cable couldn't reach it.

I didn't find that until after the enclosure was printed. Claude corrected the model, and the new version is on the printer now, which is another 3-hour print.

The thing is, I could have caught this myself before that first print. Looking at the design, the offset between the board and the camera opening is plain to see. Had I looked closely, I would have flagged it and had the model fixed before printing anything.

This is a case of leaning too hard on AI and assuming the result will be right. Forty-five years in software taught me to review work before it moves to the next stage, and that rule doesn't go away just because the work came from an AI.

The lesson re-learned: always check the result before moving on to the next step. Doing that here would have saved me 3 hours of print time and 8 heat-set inserts.

![](/assets/images/2026-12-26-sight-and-sound-a-lesson-re-learned-about-checking-ai-work/photo-1.jpg)
