# How Live Class Captions works

The tool is one static web page, `index.html`, made of HTML (structure), CSS (look) and JavaScript (behavior). It has no server, database, account or build step. The browser on the teacher's computer does the listening, the translation and the display. GitHub Pages only delivers the file.

## Architecture

```mermaid
flowchart LR
  Mic[Microphone] --> SR[Speech recognition<br/>browser feature]
  SR --> TR[Translation<br/>on-device first]
  TR --> UI[Screen<br/>columns, large text]
  SR <-.-> Cloud[Speech service<br/>Chrome sends the audio]
  TR <-.-> Online[Online translator<br/>used when no local pack]
```

## Speech recognition

The page asks the browser for speech recognition through the Web Speech API (`SpeechRecognition`, or `webkitSpeechRecognition` in Chrome and Safari).

- `continuous = true` keeps listening after the first sentence.
- `interimResults = true` reports guesses while the speaker is still talking.
- `lang` comes from the "I speak" dropdown (for example `en-US`, `ru-RU`, `cmn-Hans-CN`).
- `onresult` fires many times per sentence. Interim results (`isFinal` false) are shown in gray at the top. Final results are translated and added to every column.
- `onend` restarts recognition while the page is running, because Chrome stops after silence.
- `onerror` maps codes such as `not-allowed`, `network`, `language-not-supported` and `audio-capture` to plain messages.
- If the browser has no speech recognition, the page shows a message and disables Start.

## Translation

`translate(text, source, target)` tries two routes:

1. **Chrome's on-device `Translator` API.** One translator per language pair is created inside the Start click (the API needs a user action) and cached. Chrome downloads a language pack the first time, and the status line shows the progress. Once ready, text is translated on the computer.
2. **Online fallback.** If no local translator is ready, the page sends the sentence to `translate.googleapis.com` with `client=gtx` and reads the nested JSON answer.

A label under the status line says which route handled the latest sentence. If both fail, the column shows the original text in parentheses. If the target language equals the spoken language, the text is shown unchanged.

**Risk:** the online address is not a documented Google service. It can change, be rate-limited or stop working without notice. The documented alternative is the paid Cloud Translation API, which needs a key and, for a public page, a small server in between.

## Faster captions

By default the page translates only final results, which arrive after a pause of a second or two. The optional mode translates in chunks while the speaker is still talking.

1. On every `onresult`, split the transcript into words (characters for Chinese, which has no spaces).
2. While the unshown words number at least the chunk size (10 words, or 20 characters for Chinese), show the next chunk and update `committed`, a record of how many words of each speech result were already shown.
3. Show the remaining words as gray interim text.
4. When the result becomes final, show what is left and forget that result.
5. When recognition restarts, clear `committed`.

A chunk can end mid-sentence, and Chrome sometimes revises earlier words after they were shown. This mode was tested with a simulated microphone only.

## Interface

- One `<section>` per selected language, laid out with CSS grid (one to three columns, stacked below 700 pixels).
- Colors and text size are CSS variables (`--bg`, `--text`, `--fs` and others). Light and dark themes switch the variables.
- The newest two lines are bold black. Older lines are dark gray. Only the latest 40 lines per column are kept.
- Hebrew and Arabic columns use `dir="rtl"`.
- The font stack includes Microsoft YaHei, PingFang SC and Noto Sans SC for Chinese.

## Other browser features

| Feature | Use |
| --- | --- |
| `localStorage` | Remembers languages, text size, theme and options |
| Screen Wake Lock API | Keeps the screen awake while listening |
| Fullscreen API | Full screen button |
| `Blob` and download link | Saves the transcript as a text file |
| `<dialog>` | Help window |
| `fetch` | Calls the online translator fallback |

## Hosting and updating

The page is served by GitHub Pages from the `main` branch. HTTPS matters: browsers only allow microphone access on secure pages, and over HTTPS they can remember the permission for the address.

To update, upload a new `index.html` to the repository (Add file, then Upload files) and commit to `main`. The site updates within a minute or two. Reload with Cmd+Shift+R or Ctrl+F5 to bypass the cached copy.

## Privacy

The page stores nothing on any server. In Chrome, audio goes to Google for speech recognition. In Firefox 160 and later, Mozilla describes speech recognition as running on the device. Translation text stays local when Chrome's translator is ready, otherwise it goes to the online translator. Settings are kept in `localStorage`, and a transcript exists only if someone saves it.

## Testing status

| Browser | Result |
| --- | --- |
| Chrome (Mac) | Worked, with on-device translation |
| Safari (Mac) | Speech worked; translation depends on the online service, which failed in one non-Chrome test |
| Firefox (Mac) | Speech worked; translation depends on the online service, which failed in one non-Chrome test |
| Chrome (Windows), Edge, iPad | Not tested |

Automated checks drove a real Chrome with a simulated microphone and covered language switching, saved settings, the help window, the unsupported-browser screen and the chunking logic. No test has covered a full class with a wireless microphone and several speakers, Windows computers, real translation quality for specialist vocabulary, right-to-left layouts or sessions longer than a few minutes.

## Known limitations

- The online translator is undocumented and may stop working.
- Speech recognition and on-device translation are browser features that differ by browser and version.
- Translation lags the speaker by a second or two, and sentences are translated one at a time without context.
- One spoken language at a time. Speakers are not told apart.
- Speech recognition needs the internet. Distant microphones and echo reduce accuracy.
- Not suitable for sensitive content in Chrome, because the audio is sent to Google.

## Changing the code

The script runs top to bottom in labelled parts: language list, settings, selects and columns, translation, transcript, speech recognition, events.

- Add a language: add an entry to the language list (name, speech code, translation code).
- Chunk size: edit `size` in the `onresult` handler.
- Lines kept on screen: edit `MAX_LINES`.
- Colors and default text size: edit the CSS variables at the top of the file.
- Test in a real browser with a microphone before publishing any change.
