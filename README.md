
<img alt="screenshot" src="https://github.com/user-attachments/assets/a55ab037-f617-456a-926b-219ec37b4bb5" />

</details><details><summary>Run</summary>

[Run](https://bacionejs.github.io/battito/battito.html)  
  
</details><details><summary>How</summary>

This app is designed mainly for a tablet. If you want to try it on a phone, click fullscreen and use it in portrait mode.  

🚨 Requires a modern chromium-based browser.  

To get started, watch the Tutorial, try the Samples, then read the Guide, Optional, and Instruments sections.  

</details><details><summary>Why</summary>

Q: There are so many free apps better than this. Why would anybody choose yours?  
A: I made this app because there was no **mobile friendly** solution for producing music for size-constrained games.  

Q: Okay, I understand why the output needs to be small, but why did you make the UI code so small?  
A: For minimalism, for fun.  

Q: But if somebody doesn't need small output, why would they want to use this app?  
A: For minimalism, for fun: it's the world's smallest!  


</details><details><summary>Tutorial</summary>
  
https://github.com/user-attachments/assets/ff8f344e-feaf-4847-a927-f1cbe8148906


</details><details><summary>Samples</summary>
**After opening a sample, click the sequencer corner to play it**  

[Beatnic by mBitsnBites (simplified)][beatnic]  
  
[Ambidumbi by Gargaj][ambidumbi]  

[Posiedon by Jake Taylor (ferris/yup)][posiedon]  


</details><details><summary>Guide</summary>

1. Click on the column headers in the **sequencer** to hear what the preset instruments sound like. You can select multiple columns/rows in the sequencer for **playback**, but when **editing**, select only one **row**. The last **column** selected is the one that will be edited. For example, select drum, bass and lastly lead to **hear** drum/bass and **edit** lead. The sequencer constantly loops over the selected sequencer columns/rows. Click the corner to toggle the whole song. Looping is **live**, meaning it regenerates every time, so changes you make are reflected in the next loop. This is helpful when editing a small section, as the changes are almost immediate. An **improv** browser tab will be created the first time you click a column. It can be ignored or closed and is useful for discovering a melody. For example, toggle your whole song on, toggle off an instrument, and improvise that instrument.
1. To enter a note on the **piano**, select a column/row in the **sequencer** and click the intersecting cell to select a pattern ID. Then you can edit that pattern on the piano. To advance the pattern ID number just keep clicking in the sequencer cell. You can reuse a pattern ID. When coming back to edit a pattern, don't click the sequencer cell as that will advance the pattern ID, just select a column/row.


</details><details><summary>Optional</summary>

- There are 8 preset instruments, but you can also select a track and configure the **synth** (see the Instruments section below)
- To **export** html/wav, long-press the waveform visualizer. Use the html file for your game and the wav file for whatever else. It exports the **current selection**: whole song or ranges. Also a URL is exported to the clipboard.  
- To save your work for future use, copy the **textarea** to a separate text editor. To **import**, paste in the textarea.
- The **textarea** can be edited. Changes are **live** just like the other components. This is especially helpful when adjusting envelope values, as they have a large range.
- To change the tempo, edit the `bpm` value in the **textarea**. Song length can be up to 4 minutes at 120 BPM and 8 minutes at 60 BPM.  
- The piano roll is only 4 octaves wide but you can compensate by setting the oscillator **octave**.
- To **hide the sliders**, long-press the sequencer corner.


</details><details><summary>Instruments</summary>

---

The synth is a **2-oscillator subtractive synthesizer**. This means it starts with harmonically rich sounds (from oscillators) and then carves away parts of the sound to shape the final timbre.

To configure an instrument, click on one of the sequencer columns and manipulate the sliders. And like any other value, including sequences and patterns, you can configure the instruments from the **textarea**.

Understanding these settings is the key to sound design, allowing you to create everything from deep basses and soaring leads to percussive hits and evolving soundscapes.

---

`vm` Volume Master

The final volume control for the entire instrument patch.  

---

`nv` Noise Volume

Blends white noise with the oscillators. Essential for percussion (snares, hats) and effects (wind, static).  

---

`1/2` Oscillators

`v` Volume - The volume of the individual oscillator.  
`w` Waveform - Selects the basic timbre: Sine, Square, Saw, Triangle.  
`o` Octave - Shifts the oscillator's pitch up or down in octaves. A value of 7 or 8 is often a good middle C starting point. Setting `o2` one octave below `o1` can create a sub-bass.  
`s` Semitone - Fine-tunes the pitch in semitone (half-step) increments. Useful for creating musical intervals between the two oscillators (e.g., set `s2` to 7 for a perfect fifth).  
`d` Detune - Fine-tunes the pitch by a very small amount. When `1` and `2` have slightly different detune values, they create a rich, thick "chorus" effect. This is key for pads and big leads.  

---

`e` Envelope

`a` Attack - The time it takes for the note to fade in. 0 = instant, percussive. High values = slow, swelling sound (pads).  
`s` Sustain - The time the note is held at full volume. 0 = the note immediately starts releasing. High values = the note is held for longer. A percussive "pluck" sound would have low `a`, `s`, and `r`.  
`r` Release - The time it takes for the note to fade out after the sustain period. Low values = abrupt stop. High values = long, echoing tail.  
`1`/`2` Routes the envelope to modulate the pitch of Oscillator 1 or 2. Essential for creating kick drums, toms, and laser/zap sound effects.  

---

`c` Cutoff

`t` Type - The type of filter: Off, High-Pass, Low-Pass, Band-Pass, Notch. Set to Low-Pass for most classic synth sounds. Use High-Pass for hi-hats or thinning out a sound.  
`a` Amount - For Low-Pass, lowering `a` makes the sound darker and more muffled.  
`r` Resonance - Emphasizes the frequencies around the cutoff point.  
  
Depending on the cutoff type `t`, you must set `a` or `r` or there will be no sound.

---

`m` Modulation

`w` Waveform - The shape of the modulation signal: Sine, Square, Saw, Triangle. Sine/Triangle gives smooth modulation. Square gives an abrupt on/off effect. Saw gives a repeating ramp.  
`s` Speed - Low values = slow, evolving changes. High values = fast, aggressive modulation.  
`a` Amount - The overall intensity.  
`1` Modulate the pitch of Oscillator 1.  
`c` Modulate the cutoff frequency. A slow sine wave creates a gentle sweep. A speed-synced sawtooth or square wave creates a rhythmic wobble or wah effect.  

---

`d` Delay

`s` Speed - The time between echoes for the delay effect.  
`a` Amount - The volume/feedback of the echoes. Higher values mean more echoes that last longer.  

---

`p` Pan

`s` Speed - Moves the sound left and right.  
`a` Amount - The depth.  

---

</details><details><summary>Advantages</summary>

<table>
<tr><td><b>Export</b></td><td>Exports your song as a <b>ready-to-run HTML page</b> or WAV file</td></tr>
<tr><td><b>Pianoroll</b></td><td>Intuitive note input and song visualization</td></tr>
<tr><td><b>Feedback</b></td><td>Parameter adjustments are heard immediately</td></tr>
<tr><td><b>Overdub</b></td><td>Input notes while other tracks are playing</td></tr>
<tr><td><b>Selection</b></td><td>Comprehensive selection mechanism</td></tr>
<tr><td><b>Scriptable</b></td><td>Raw JSON can be edited live</td></tr>
<tr><td><b>Improv</b></td><td>Has a tab for live-jamming</td></tr>
<tr><td><b>Live</b></td><td>Regenerates every loop</td></tr>
</table>

</details><details><summary>Benchmark</summary>
  
Generating the song Ambidumbi, [Battito][ambidumbi] is 70 times faster than [Sonant-X][ambidumbisonantx] and slightly faster than the [pl_synth][ambidumbiplsynth] WASM solution


</details><details><summary>Lineage</summary>
  
The synth engine portion of this sequencer is a port of Jake Taylor's [public domain](https://github.com/parasyte/sonant-rs/issues/16#issuecomment-2979650137) [Sonant](https://www.pouet.net/prod.php?which=53615)



</details><details><summary>Size</summary>

The game-ready html **export** (engine + song) is **2k zipped**, thousands of times smaller than a wav file, and the entire **application** source-code (interface + engine) fits on a **3x5 card**. No external dependencies.  

<a href="https://bacionejs.github.io/bacionejs/viewsource.html?file=https://raw.githubusercontent.com/bacionejs/battito/main/battito.html" target="_blank"><img width="200" src="https://github.com/user-attachments/assets/3c05b272-5a1c-4e89-ae25-4a4a2771a295" /></a>



</details>



[beatnic]: https://bacionejs.github.io/battito/battito.html#eJyt0s1ugzAMB/B3+Z99iJ0vklepODDa08SGStUeqr77REyrhtGphykSScAY54ev+BgHZDaGcDp2/eeEvLvizMjiPeHCyIbwzciJMOlur9NZ7kGiQYIcCZPu9joduiX7YdL9EdmnOK8YmQkHKVN/QhZC3yH7Obw/zskdYbiU9wZ9feh00gqGXj81lRT7DtkyYZyQHWHskIUJX2etdj5mZMJ8QqYyWsKIvNuxWDJl/MuqbW+0MhQ1DGrIvI0oihgUsURJOcus2DSKKMYsjtEbr45GHU3laNk5hfRcOUZ15JgqSVbJoJLBVJLBVZKl5A1JdXCLyHrok9fPzdqPk1R+cbMHDSuffacH2b+n5xubttswLHzJ/8HHsnRiUD92sW7F9NSKQvbRitav0Xwq1/hYb9K6SOxdHdPSjm3zK99T1iBbuTQiSBX7yOjWNeide+zLn18qXJ2ibW/t7QclFfsr

[ambidumbi]: https://bacionejs.github.io/battito/battito.html#eJy1VsGOozAM/ZecfYidBEJ+BXHotj2t2KnaUXsY9d9XiQMlEAKz01UEJokx6D3n2V/i16UXrpIgPq+H4++bcO2XuKNwZAyIBwonQXygcA2IG89ObO4UzIPNB7ELz05szgc2NzZX4SpVKRBnFA5BnNnr+MnmIFytpX+6CodUgegfYafn93uO1vPn+yN/ifdOvHfh2YVnf+78o71wpPzPCddK4IGTMZl3IC7CtS2SAn+N7uF5uvJaX/dLbNc9gaG1xMjSz5BFmWLbyEbmsFWMraEBW0/BG6ANGcLgUgrufBCPAdw1t52jg5ZB1SPo8ydvS/upR7Avet6V+WjRJgT5BSwwVFUDQ7VNGNLMkDUJRcgUKaaoVjmOEClyZPTaAUjmc46QzCLlv7GSQVUVUGUnYqcFrqjHxJdD7lPE9DpZ5nhLfFU94Guz+BLZHMCWAUZCRhgZYaJEYVBWL4ARKLkma4nCKAuoDKBZT3fEJvphya+DNnhqCagVoKFCxIojet9CxCV1UbDqInXE1NmUOrukzsRiUKSOmLpRu0Ie7xSvSBzpUmHwv+1pU6BhfhmoJnPzXv36WYRlKcolznYU3IxSbUfB7SgbHruibKEyJqxM9Ntu67ddqa9jro7Pu5LVjF1M2sQoTlaDBR1HUxeLbaj6PmHnHcwC80k3o+YCvXDe8vhmeRzVIFsgfVHKdTCojTY5YGN7OGiAlrs1gIqoRhGo5bJ/mUp3nE/hRF3DYLOAahPu890gvIatv9eAugmWz6N9SbheSjgqFSJ7K6OAE6DxJURn/6Mo5GXqopCjTLgjm+fOaK/Mq2eitsOZaFIBr5k8zNfe4VDIbHcjV3qbHI+z8sspH3BnFiIfjH/ENjDg78yHgX96K+j9//xayCefRTpkU9c9u+dfzzPs/Q==

[ambidumbisonantx]: https://nicolas-van.github.io/sonant-x-live/#N4Igzg9gdg5gMgUyiAXARgKwBYA05owAiAhgC7GoDaoEYAxmgPoR2moCcetDjAJgmxQAGLvSb9SAVygJUIkNyYAPJADc5onqogAbVACYMGTUwDuxVQgBmEAE4BbVAGZN%2B5qw6u%2BAjQvpuJaVl0XD86NxUodWEvbT0UQ2Mwt3NLGwdnPCgIAEswBEYrYn5bXzVGMnI6AGtUNCEGhrxysEkwchzkBIAONF7mqMZbBB0EYny6xqaQcvtx0gRS9CEANjwrJUKcnQWllxANwuGAR2cAdmnD4cgoYig6YO7u9c3%2BHWIAT0ZSHPtHl%2B87y%2BxHsgjQ%2BjQAIADncjghTuhobCQYJ9Po8DobMwxHCEfJMRBCpsrCc6hisST4ahQgSKqCDPpniBaalrHZHDEQFCqCIRJD0fycILBbyhTgBeKALp4OhUUBdSjglxoJzPFXGTCirU4bW6nVCtCcFVqpyQzX6vWWi2SgC%2BOHlVDQhqFWD5WGVGHRVu9%2Bqda2NLr5GB9IdttvtYSYLEEZxM3kE8kU8aCviTkWiiZxcQMRjjrPSHPRyXcgiZ3ACPk55eTMjqZf8jHTqYb2YSueL%2BfZBiyuXyhWKizKg0qxBqkymA1UjFa7WInVQGBWTiXk6GIzGE2WE5mgzm7UH6HYnAOxO2u27J9xBkum2u0DuDxzoUOb0%2B31%2B%2F0vr%2BB9ISz82MJQFenKHIBdIJuShJJpSeKQUSwH4hSpKcrSKK%2BCyFhshknLciglAuLgBE4ERJE4LgxhrKRhE4Bg0ogLKeEOnhIYWqxLHsWxbHhkxlAcXxnH8Vq3EgAqSoCeJLFOpwgkScJokQhJilWn6SmqUJdo8U6kIycpTpqfpQhyY6ek6QZZm6mGGmRiWqD1jwEjNvZAgplWOJNq5Wi6I5ZiYQWjluNGtleA5HkVlItahY2aj%2BYwraZuEjCdth8jZHkBRFCUOZJOUI5jlujSrjOHRdPU27lMMozjMEpUFTuU57ueh5FocVhngezXEshhg3muNwPtVaxfiMb4%2FH8mRDUC4F1BgsaXmBMG%2BKByK%2FohUE4gtKEUp1VKIsySE7fsqG%2FhgkJ7YSSUcvIuGKmKZq3eZvpCnRDHUCJjpOMYpl6uqD3epZEZJoFKB2eIlbxaD4XBODUVRGS1mtokea%2BV2kVA3ZYUxYEEXxRE0WRXFXgXb4qV9hlB7yDlpBVLUnItG0xVDlOFUbsES4rnVjANe1TjHi1bVLPILXIWcrqC7eCB9fc1X6INL7DV8o1QwC35TSBAGwhtYuMGBaGbWtPCa3BQs7atCFwbrptEzhPKcXddtiqK9toM9cpvXhP0%2Fd9H2%2Bt7kne57tu%2B0KQd8iHweff9NA4mjcYhdDWNK9Z7mnUmCPtkmVs4zZwPBWDueQzF7lZwTHbI8lPZpf2mXoOCq65TTfR9IV9Nzl0FODMzVV1o3q5c0shj%2FlsOwHvsxsIisKw9XetxS6gZxMnLk2K%2BNi9vrrZyj%2BrQGG3Ny0QWd2IG8hptj3DtIbTSWK690SQYWkKNXTb2pOw7rFOy7jFu7xgefapAc%2Bv%2FRSgDDI2mEoDDwKBjxJjjrHZy2M4xFzjGnJIGcy6XS8EDKBDYYHFgTnUIs1ZEHFmQYTNBxNezpQHALOuVNRwN2mHTWc85aYd3XF3EI2Bsq7nmAeC4AJWrD2oZeHeVwJb3lnn%2BLWKtl4JGVvLVWmBZpLW3sfJEQELZwWgqog%2Bp89ZmwPhog%2Bmc8DXQAeKMUXpbZShlK7US%2FssCxg9g436Lpf5oGcX7NUwZg7PFDo4rARonCxhARGeSapXQumVFgSxfsokaicC4N0QYBS5kwLgL6kdrKYNgfvaBcDE5pjxtDEh1krYEIbEDeo%2BdMb5IMOjGGGZYheTbCghsZSK6kyoYzCotC8qlWbkwtuq5O6bk4aEWYPD%2B7YH4fzC8uj55TzETPR8kDB7SI%2FCvV48jdb1E3trDW2jlGq1Nlok2RttoIlOufYW5tfzgiZHfLC6CuRPzMsKcx7z9Af1egqUO8TgnB0caqH24THYRPcZYiFkTXE%2B3%2BT7IFvifGBl9OC6JKKBTulcUZZi4dAXwqRaHUFKK3SQrRe4uJsK8V%2BIJUi9xYKSVCm8e4o0zjmWZPAaWHJ3kawFLcnjFOWZmndHKTwdpxYY64LzpKgukUiHVhLtWYxIkKFV3au2Sm1NxwDIZiwpmbDNzsCEIa3ukyDBOA6kPRqeyNqekWZLFZ7NV4Kw2WrQEa8VpqP0UcwxtJTmwR0Rc9C%2B1%2FVHX3o8vy1scWmXRDG6x9FbGvK%2Bi49i2Lv5%2FJ%2Fhmx2%2Fsw7pufjm3FgDPaWTorYCAphEAlXqIYAYvAAAKlRFglXYDaIAA%3D%3D

[ambidumbiplsynth]: https://phoboslab.org/synth/#eJy1VEmWrDAMu5AWkYcMZ+Fx/2v8ZydAqOpe9OJDgZOYiuRBOcgijuM4BgCIOxQDoF0TsMQF6ey8JiwVCm2loHd0UAhCBCAMIv3EEWN5PffKieOgKKgdVAe9YL/IsXwM34kjV6yApqDLx9d1fh1+L+cZ27crHEEH2K/JFYFXrXqHMwYEElG6oUPsxKEwfD6Ous09gE7EL6L5uMiRDn47akb0g4PTMUPoc3WZoH9n/2WGBHmPYbCjZ+wMgrkfnnvDArMK6l8s1B98Ju7FAUCmTXQAzQJRapYaeMOs0QVxwaTdMH/x3e/fiJACdmZloy2jbIpaS0HrUDSdlAzdv/i96d3QD6Mfh5PKrZIUiaxxlCI04+Zo0cpiJTrd2wLHpgHcCojgreGyWwksUvEsZXd7SQtqAy0E0rK/+iMMe4RB1dwm7FJGEAqt2UcoAhZAXhIB3Nwyr4LWS8GIDLOsxDZwifxpqJfYM7WzvG1xnuQn3cU5wEwWecdf/xAE/gdG5jpSbJnqvQu7zBNlkyQwyigQlZBcnCJVX6kBZN7rvLhb62U2LXybXRHn+Q8g5yGw

[posiedon]:
https://bacionejs.github.io/battito/battito.html#eJy9WMty5CoM/RetWSDxsv0rqV7kdrKaykxqeipZTOXfb4F4ycZ2597MtItGgJB56ByEf8M/ry+woLUKfv18vH67wfLwG94QFpxJwTvCQgp+ICxBwQ1h0QqeOHsjWNAFBe8Ei1Hwg2CZFNyIlTh7foQFdRRusFCgoOD5JyyURbb0zLrXX+ll19gFNVkF16hqtYKX96TxcuPsERbSQcEL93+5woIKnm6weAVPsb8hBa+s/RrLARV8f+NxxwlPTkGcKypSqIwqud55SrtVTlnla76uX5UvCl5heXhAR70xZ0XJVUm80gVRmlm6qAe007C/tP13rKGnWk5Wo0Ux29rHumoHrRG1G93yts345Dh5fG1s61m6NjYep7dfYJOTTTqxNdqOltGHy+VDMX7czPAxAj4o4ENkBHwCwwcFfMys5wygCSdkAKGOP0YQMoKQEaQZQXqMHmL0+JnBgwweLcETtACPFtAhYxg6ERScdJdvgTNuP6vXBTpjs/sPUpA1bUt4uRuluRGlpRV75+WPe+IOKQ31rOe6JYLR8F5GC7wnkz4gNHOwIxh78o7oRD1MQqSc8sMU1JRSWaJSX/qV9pVeJTMbYRtdn1rey6fthlOEUcl72eYUoVXyJkf4Gq9SslPLe/m0PacI4JL38vEIE4FI4iAhZZIb0mDtY/wOxdWWLCHZJltKSWeiKmWmo5Lcdh153WwdoS1oGRJhXodGg7Fmo1d2Io2+zKGNXlrETPqF+tEMVqWM0fLIat7LZ+1ne3vc/iXehXW+Ne9lw7NP+2banma58dU6BJuHIVjwzFfIfDUzXwXBV77wVaBAma4mnEbnh2G+CtMeXSHTFc7zUQCmPTNWYMYiZwVnxXOsUNYhm2dKKsneqZfjsHX8hTYo4daiXsK26Ra4uQq7rJvc1Unt4t6ifmU5R1XNYvjTlmX0c0hMdzzdkWqmUZgjXdSLA9WODtR8H7jBYtstYc7euvFRPD1TXb4lRLfbd9LYOzqpGTspEt3npfd5Y59sTaY7WP2ee1fD/mTn4u760+G5Ucy9tnI2ljMfiTbCiRb6+cRK8zTn2NP0ARmyUvO1+TB40+xmxhs/8rIcuTldYunkTJubqAzbciit2cOiJ+9H0tFeca/oFia5g61xtUuPr/V9u1ZBYXpo09700lPdi/bvt3dvqbDRSn19lLk8/j9I4g1fIf0fm52Nwbyk5X6O27Kc+1h7/cY/ZX+74v/VH6r9/oaFI5DiCqWoRyhFCVNXrlgu4xSdjYjZDVnOr1j+6DQoh0HGKmWwJkpJcKVZngbym5GtcD37prRuX+mtL75Ia7b+VE23wWutWL7fVtY+sNdq+hbReyhtLX/eFbez3Y5wNLp9ra+y1c+wAkULmEyjs0xi5PjLKvLHoMFXCP3JiAmDOcDInKN6WwImtwJJcP2Rdv5Qfho2jvWybjvSvIpJb/73az/T2qVExn6j9xfT5fJx+fgXPqXL3A==
