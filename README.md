# Make an animated reel with Claude

The prompt and guide behind my Kerala reel, the one where an AI made the whole video. No photos, no stock clips, no editing app.

## 1. Set up Claude

Open the Claude desktop app, go to the **Code** tab and pick an empty folder. The Code tab needs a paid Claude plan. [Setup guide](https://code.claude.com/docs/en/desktop-quickstart)

## 2. Paste this prompt

Change the [brackets]. You can write in any language. I asked in Malayalam.

```text
Make a 30-second vertical reel (1080x1920, 30 fps) about [TOPIC] for [AUDIENCE].

- Fully animated: draw everything with code. No photos, stock clips or copyrighted music.
- Check the facts online first, and look at references so real places and objects are recognisable.
- Give every scene its own animated background, a short title in [LANGUAGE], and one thing people will recognise instantly.
- Strong hook in the first 2 seconds. The last frame should lead back into the first.
- Make original music that matches the mood, with sounds for what happens on screen.
- End with a question people can answer in one word.
- Look at the finished frames yourself, fix anything that looks wrong, and tell me what you fixed.

Give me an MP4, a cover image and a caption.
```

This is a cleaned-up version of what I asked for, so you can reuse it for any topic.

## 3. Ask for the plan first

If you want to see the idea before Claude draws anything, add this:

```text
First show me the hook, the scene list with timings, and why someone would share it. Then build it.
```

## 4. Make Claude check its own work

This made the biggest difference. Claude can open the frames it renders and look at them.

```text
Render one frame from every scene, look at them closely, and list everything that looks wrong. Fix it, then check again.
```

In my reel it caught overlapping letters, a goat standing on a floating rock, and a gull flying across a shop sign.

## 5. Change one thing at a time

Small, specific requests work best:

- "Scene 3 is too busy. Keep only the elephant."
- "Make the first second faster."
- "The title is hard to read on yellow."

## 6. Add a voice (optional)

The voice in my tutorial was made with ElevenLabs. Use your own voice, or one you have permission to use. Give Claude the audio file and ask it to match the scenes to your words.

## Be realistic

- The first version won't be perfect. Expect a few rounds.
- Listen to the sound and read every word yourself. Claude can't hear the music, and it can get facts and spelling wrong.
- If it says a tool is missing, let it explain what to install and why.

Made something? Tag [@codewithanandu](https://www.instagram.com/codewithanandu/).
