================================================================================
  3 YEARS OF FOREVER JOURNEY ♾️ — HAPPY BIRTHDAY SUBA ❤️
  ASSETS GUIDE (PHOTOS & MUSIC)
================================================================================

Welcome! This folder holds all personal photos and background music for your
birthday surprise website from Balasaranya to Suba.

Right now, no fake or stock personal photos are included. Until you add your
own photos, the website automatically shows cute pastel scrapbook Polaroid
placeholders — so you will NEVER see broken image icons!

--------------------------------------------------------------------------------
1. PHOTO FILENAMES & WHICH SECTION USES EACH PHOTO
--------------------------------------------------------------------------------
Place your 10 photos inside:
  public/assets/photos/

Use these EXACT filenames:

  01-hero.jpg
    -> Used in: Section 2 — HERO ("HAPPY BIRTHDAY SUBA! 🎂")
    -> Suggested photo: Your favourite bright, happy photo of Suba (or both of
       you together) for the main opening spotlight.

  02-first-meeting.jpg
    -> Used in: Section 3 — OUR FIRST MEETING
    -> Suggested photo: An early college-days photo of Suba or a memory from
       your initial days at college.

  03-college-memory.jpg
    -> Used in: Section 5 — MY SUPPORT SYSTEM
    -> Suggested photo: A memory from college days, studying together, exam
       preparation, or a comforting moment when Suba supported you.

  04-food-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Eating Together")
    -> Suggested photo: Sharing meals, snacks, canteen/cafe moments, or food
       memories together.

  05-friendship-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Talking Every Night &
       Sharing Endless Gossip")
    -> Suggested photo: A candid laughing photo, late-night talk memory, or
       playful friendship moment.

  06-chennai-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Missing Suba in Chennai
       & Feeling Happy When She Came Back")
    -> Suggested photo: A photo from her Chennai time, reunion moment, or a
       screenshot/selfie from when you reunited.

  07-together-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Sleeping Together &
       Everyday Comfort")
    -> Suggested photo: A cozy, peaceful everyday moment together.

  08-special-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Sharing Happiness,
       Sadness & Exam Prep")
    -> Suggested photo: Studying for semester/CAT exams, celebrating wins, or
       comforting each other.

  09-final-year-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Final Year & Emotional
       Goodbye")
    -> Suggested photo: Suba's final year, farewell, ethnic day, or college
       goodbye photo.

  10-forever-memory.jpg
    -> Used in: Section 6 — OUR BEAUTIFUL MEMORIES ("Creating Memories
       Together")
    -> Suggested photo: One of your dearest photos together symbolizing your
       forever bond ("My Sister Only, My Best Friend Forever").

--------------------------------------------------------------------------------
2. MUSIC FILE
--------------------------------------------------------------------------------
Place your birthday song or favourite emotional/happy track inside:
  public/assets/music/birthday-song.mp3

  Exact path:
    public/assets/music/birthday-song.mp3

  Notes:
  - Format: .mp3 (recommended for universal browser compatibility on desktop
    and mobile).
  - Playback: Music will NOT autoplay before user interaction (per browser
    rules). Clicking "OPEN YOUR SURPRISE" or the floating Music Play/Pause
    button will start/pause the song smoothly.
  - If the music file is missing, the player gracefully lets you know no track
    is loaded yet without crashing the page.

--------------------------------------------------------------------------------
3. SUPPORTED IMAGE FORMATS
--------------------------------------------------------------------------------
  - Recommended format: .jpg (or .jpeg)
  - Note: Browsers natively support .jpg, .jpeg, .png, and .webp.
  - For best reliability, save or convert your photos to .jpg and name them
    with the exact .jpg filenames listed above (e.g., 01-hero.jpg).
  - Tip: Keep each photo under ~2–3 MB (or around 1200px–1600px wide) so your
    website loads fast on mobile phones!

--------------------------------------------------------------------------------
4. HOW TO ADD OR REPLACE PHOTOS
--------------------------------------------------------------------------------
  1. Choose the 10 photos you want to use.
  2. Rename each photo to match the exact filename above (for example:
     01-hero.jpg, 02-first-meeting.jpg, ... 10-forever-memory.jpg).
  3. Copy them into the folder:
       public/assets/photos/
  4. To replace a photo later, simply overwrite the file with the same exact
     filename (e.g., replace 04-food-memory.jpg with a new 04-food-memory.jpg).
  5. Do the same for the music file at:
       public/assets/music/birthday-song.mp3
  6. If you preview locally, run `npm run dev` (or rebuild with `npm run build`
     if you are deploying the built `dist/` folder).

--------------------------------------------------------------------------------
5. MISSING IMAGE PROTECTION (NO BROKEN ICONS)
--------------------------------------------------------------------------------
  Every photo frame on the website uses a safe Polaroid scrapbook component.
  If a photo file has not been added yet (or cannot be loaded), the website
  automatically hides the broken image and renders a soft pastel scrapbook
  placeholder card with the photo's memory title and filename reminder.
  As soon as you place the matching .jpg file in public/assets/photos/, the
  real photo will automatically appear inside the Polaroid frame!

================================================================================
  Made with love for Suba ❤️ — From Balasaranya
================================================================================
