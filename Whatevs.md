![[Pasted image 20261217213337.png]]

It works well as a web app, since players only need a link and there's nothing to install. Here's how the reward card version would work:

1. **Home:** The player taps "Start" or "Continue".
2. **Level map:** There are 15 levels, and only level 1 is open at first.
3. **Challenge:** The player answers a few questions, such as matching a character to its meaning or picking the right pinyin after hearing audio. Include a quick preview of the words first, so beginners aren't just guessing.
4. **Reward:** Passing unlocks the next level and shows a QR card, with "Save card" and "Open lesson" buttons.
5. **Lesson:** This has vocabulary cards, pinyin, English and pronunciation audio. Anyone scanning a saved card lands here directly.

**Tools**

- **HTML, CSS and JavaScript:** enough for the whole thing, with no framework needed.
- **A JSON file:** holds the content for all 15 levels.
- **localStorage:** remembers which levels are unlocked.
- **GitHub Pages:** free hosting.

**The QR part** is only a few lines with the `qrcode.js` library:

```html
<div id="qr"></div>
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<script>
  new QRCode(document.getElementById("qr"),
    "https://yourname.github.io/mandarin/lesson.html?level=1");
</script>
```

Change the address to your own, and the level number for each card.

Design it for **phone screens first**, since that's where people will open the lessons. For your first milestone, get level 1 working from challenge to reward to lesson. The other 14 are then mostly adding content.


##### Possible Roles
- Coding and shit [1-2/3 ppl]
- Frontend design [1/2 ppl]
- Lesson planner ng 1-15 lessons [as many as possible sa atin ang magtulongan dito]
- Mascot (will voice over the pronounciation kineso) [1/2 ppl]