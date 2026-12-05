Project media (optional). The page must never request a file that is not here.

Two ways to give a card media, both edited in index.html:

1. Still in the Detail view only (what the page uses now):
   add data-poster="media/NAME.jpg" (and data-poster-alt="...") to the <article class="part">.
   The image loads only when the Detail view opens.

2. Strip on the card, with an optional hover loop:
   put this first inside the card's <div class="plate">, and only when the files exist:

   <figure class="part__media">
     <img class="part__poster" src="media/NAME.jpg" alt="" loading="lazy" decoding="async">
     <!-- add the next line only when NAME.mp4 exists -->
     <video muted loop playsinline preload="none" data-src="media/NAME.mp4" aria-hidden="true" tabindex="-1"></video>
   </figure>

   A strip makes the card about 140 px taller, so check the exploded view still fits.

3. Reel in the 3D view of the work section (mouse, window of about 1100 x 620 or more):
   every card shows a 16:9 reel on top. What it shows is set on the <article class="part">:
     data-poster="media/NAME.jpg"    a still that drifts slowly while the card is in front
     data-reel="hub|curve|score|sheet"   a small drawing made by the script, for cards with no screen to show
     data-video="media/NAME.mp4"     a real video: fetched when the card first comes to the front, played muted
                                     on a loop while it stays there; the still or drawing shows until it plays.
                                     The Detail view shows the same video with controls.
   To add a video, put the file here and add data-video to that card. Nothing else changes.

Present now:
  assistant.jpg   Manufacturing AI assistant, chat view (the demo company and its data are fictional)
  taimao.jpg      Home page of taimaotech.com (first screen, English)

Specs: 1280x720 or 1600x900 JPG; H.264 MP4, no audio, 6-12 s loop, <= 4 MB each.
