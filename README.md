# The Quiet Oracle

**An offline reading generator for Android by ksaj**

> There’s a conversation you keep rehearsing. Even in imagination, you soften the opening line. Start with the smallest thing you know to be honest.

Did a particular conversation come to mind? If it did, you’ve already supplied the one detail that makes this reading yours.

[Download The Quiet Oracle 1.0 for Android](./QuietOracle-1.0.apk?raw=true) · [Install](#install) · [Build from source](#build-your-own-apk)

![The Quiet Oracle showing the pendulum, a reading and the closing screen](./QuietOracle-1.0-preview.png)

## It started in Common Lisp

Years ago, I started writing a program in Common Lisp that could produce an instant horoscope like the ones you’d find in a newspaper. I wanted to see how personal I could make a reading sound without knowing anything about the person reading it.

Lisp made it wonderfully easy to take a sentence apart, substitute a few words or phrases and put it back together again. Unfortunately, it also made it wonderfully easy to keep adding things.

The original project grew to include several systems of astrology, calendar conversions and tables for relating one tradition to another. Every time I added a new set of correspondences, I had to work out how it fit with everything else. Eventually the whole thing became so unwieldy that I shelved it for several years.

By the time I came back to it, the technology had caught up with what I wanted to do. I could build a complete Android app, generate thousands of sample readings and test how the text would fit on different screens. I also had a much better idea of where to stop.

I finished the horoscope generator as a separate project with a rather small specification. Open the app. Get a reading. If you’d like another one, there’s a button.

I added a pendulum. It seemed important.

## How to consult the Oracle

Open the app and let the pendulum settle. The reading appears on its own. No name, birthdate, question or account is required.

Tap **New reading** for another page. Each subject appears only once per session, even if it has several possible headings. When the Oracle runs out of things to say, the pendulum comes to rest.

Close the app completely and relaunch it to begin a fresh session. Switching away and coming back can resume the same one. There’s no daily limit and nothing to reset at midnight.

## What goes into a reading?

A **Barnum statement** is a broadly applicable observation that can feel remarkably specific to the person reading it. The fun starts when you mix it with other techniques used in horoscopes and personal readings.

| Technique | Example from the Oracle | What it invites you to do |
| --- | --- | --- |
| Barnum statement | “You find it easier to offer help than to accept it.” | Recall a time you did exactly that. |
| Rainbow ruse | “You enjoy good company and still look forward to the journey home.” | Recognise two apparently contrary sides of yourself. |
| Flattering observation | “When everyone else is in a rush, you notice what is missing.” | Recognise a strength that others might overlook. |
| Implied knowledge | “There’s a conversation you keep rehearsing.” | Supply the other person and the subject of the conversation. |
| Open-ended prediction | “A casual suggestion could lead to a useful introduction.” | Watch for an ordinary event that fits the description. |
| Reflective question | “Whose approval have you quietly outgrown?” | Put a name to a relationship and consider how it has changed. |
| Advice | “Patience will serve you better than persistent questioning.” | Decide where that advice might apply in your life. |

Take the question about approval. It skips right over *whether* you’ve outgrown anyone’s approval and asks *whose*. By the time you’ve thought of a name, the reading has become quite personal.

## Random(ish)

Consider this passage from **Friends & Family**.

> Someone close to you may be carrying **a private concern**. A pause has given you cause to wonder. Patience will serve you better than persistent questioning.

Now replace the words in bold with any of the following.

- **an old grudge**
- **the weight of a personal crisis**
- **an unspoken resentment**
- **a secret they would rather keep**

The other two sentences still work, word for word. Yet the person you pictured when you read *an old grudge* might be somebody entirely different from the one you pictured when you read *a private concern*.

The follow-up sentences have interchangeable parts of their own. Here are three actual templates from [voices.js](./assets/voices.js), with the alternatives laid out for readability.

```text
Someone close to you may be carrying
    [a private concern / an old grudge / the weight of a personal crisis /
     an unspoken resentment / a secret they would rather keep].

A [pause / change of subject / short reply] has given you cause to wonder.

Patience will serve you better than
    [persistent questioning / unsolicited advice / pressing the point].
```

Those three lines alone give **5 × 3 × 3 = 45** possible paragraphs before filtering. The trick is deciding which phrases belong in the same set. *Carrying a personal crisis* sounds a little odd. *Carrying the weight of a personal crisis* fits the sentence, so the extra words travel with that particular choice.

### How a page comes together

1. **Choose a theme.** The Oracle favours subjects that share a thread, such as unfinished business, personal boundaries or things left unsaid.
2. **Draw unused subjects.** Version 1.0 has 36 subjects across six themes, with three headings apiece. *Friends & Family*, *Someone Close* and *Your Inner Circle* all draw from the same subject. Using one retires all three for the session.
3. **Assemble the sentences.** An opening observation can lead into a supporting thought, a question, a piece of advice or a combination of these. Some ideas stand on their own.
4. **Listen for the machinery.** The generator checks for repeated word roots, phrases and sentence openings. Changing *extreme* to *extremely* won’t sneak it past the filter. And if the first sentence says *you may*, following it with *you might* still sounds like the same writer hedging twice.
5. **Measure the page.** The app measures the rendered text, including the headings and the space needed for the artwork and button. It tries shorter alternatives or fewer sections to keep the reading on one screen. Only subjects that make it onto the page count as used.

The 1.0 vocabulary produces **5,188 distinct pieces of text for individual sections** after filtering, ranging from a single sentence to a full paragraph. A page can contain up to three sections. Random choices give the readings variety. The rules give the sentences a reason to be together.

## Under the pendulum

The Android edition uses a small Java activity to display an HTML, CSS and JavaScript interface. The language engine runs entirely on the device. It needs no AI service, network connection, personal information or sensor access. All session history stays in memory.

The Quiet Oracle is intended for entertainment, mentalism and reflection. The pendulum is pure theatre.

## Install

Download the signed APK and open it from Downloads on Android. If prompted, allow your browser or file manager to install the app, then tap **Install**. Use Android 6.0 or later with a current Android System WebView. The app is designed for portrait use.

## Explore the source

Open [assets/index.html](./assets/index.html) locally in a modern browser to try the reading engine. Reloading the page starts a new session.

| File | Purpose |
| --- | --- |
| [voices.js](./assets/voices.js) | Themes, subject families, heading alternatives and language slots |
| [engine.js](./assets/engine.js) | Grammar expansion, filtering, ordering and session history |
| [display.js](./assets/display.js) | Text measurement, section selection and transitions |
| [style.css](./assets/style.css) | Typography, illustrations and pendulum motion |
| [Reader.java](./src/Reader.java) | Android activity hosting the bundled interface |

## Build your own APK

Use Bash, zip, JDK 21, Android SDK Platform 35 and Build Tools 35.0.0. Adjust the paths for your machine.

```bash
export ANDROID_HOME="$HOME/Android/Sdk"
export KEYSTORE="$HOME/quiet-oracle.p12"
```

If you don’t have a signing key, create one once and keep it outside the repository.

```bash
keytool -genkeypair -alias oracle -keystore "$KEYSTORE" -storetype PKCS12 \
  -keyalg RSA -keysize 3072 -validity 14000 -dname "CN=Local Oracle Build"
```

From the repository root run

```bash
bash build.sh
```

The signing tool prompts for the password. The script signs and verifies `out/QuietOracle-1.0.apk`. A locally signed build cannot install over the published APK signed with a different key.

## Development checks

Run the language checks with Node.js. The layout checks require Python, Playwright and a Chromium executable. Set `CHROME` to its absolute path.

```bash
node tests/audit.js
CHROME=/path/to/chromium python3 tests/screens.py
```

The layout check runs through each session until the closing screen, checking for duplicate subjects and overflow at various window sizes and simulated font scales. These are browser checks. Android WebView rendering can vary by device.
