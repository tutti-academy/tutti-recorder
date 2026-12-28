# Tutti Recorder

<img src="teacher/hold.webp" alt="Bruno, with his recorder" width="190" align="left">

This is the home of **Bruno**, who teaches the recorder in [Tutti Academy](https://tutti-academy.github.io/), a free app to learn an instrument with a teacher, reading the score while the accompaniment plays.

He is made for school: the soprano recorder that nearly everybody has had in their hands, with **German fingering**, and songs that everybody knows. For whoever has a Baroque one, he knows those fingers too.

<br clear="left">

## Play it

1. Open [Tutti Academy](https://tutti-academy.github.io/) on a phone, a tablet or a computer. There is nothing to install and no account.
2. Tell Maestro Tutti, at the door, that you play the recorder. Bruno will be waiting for you.

## What is in it

- **Nineteen units**, from B, A and G to a small concert, with about a hundred and fifty pieces: songs from Spain, Latin America and the rest of the world, carols, old dances, and the tunes by Mozart, Verdi or Beethoven that everybody plays at secondary school. From the first day there is also something to play with somebody else.
- **Forty-seven lessons of about five minutes, where one does things**: touch the holes of the drawing, blow until a boat arrives, tap a rhythm, put a note on the staff, find out by ear, put things in order, check oneself in a mirror. They are made for a child alone with a tablet: one or two short sentences on each page, which the app reads aloud, and music at the end.
- **From the very beginning**: the first eleven lessons go from the case to a whole song with B, A and G. What it is made of, soft air and “too”, the left hand above, the first note, how to dry it, where the hands and the shoulders go, and the detective who looks for the finger that leaks.
- **A lesson for each new note**, and others for what is hard between two notes: B and C, which change places; the leap to D; both hands at once; the crack of the thumb.
- **Lessons about music**: long and short, the staff, the dot, three in a bar, where to breathe, what to do with a hard bar, rounds, a steady beat, playing for somebody.
- **By ear**: he plays and you give it back, or he asks and you answer.
- One piece of advice for each song.

The songs and their accompaniment come with the app, because they are for any instrument.

## How it is made

```
library.txt          who makes the library, its name and its licence
teacher/             Bruno
   teacher.json      his instrument, his course, his lessons and what he says
   es.json           the same in Spanish
   ….webp            his drawings, and those of the lessons (lesson-….webp)
   voice.mp3         a few notes, for the guide of the app
   line.mp3          the same notes, prepared to phrase with them
   model.glb         the recorder in three dimensions
library.py           checks it all and turns it into what the app reads
```

To build it you only need Python 3.10 or later: `python library.py build`, and `python library.py try` to try it in the app before publishing it. When a change reaches the branch `main`, GitHub publishes it by itself.

## Help us

We do not teach the recorder, and it shows in places. **[What is missing](TODO.md)** says where somebody who does can do the most good: nobody has to know how to program.

[Make a teacher](https://github.com/tutti-academy/tutti-academy.github.io/blob/master/docs/make-a-teacher.md) explains every file.

## Licence

- **Our drawings, texts and `library.py`** are under the [GPL-3.0](LICENSE).
- **The recorder in three dimensions** (`teacher/model.glb`) is [Recorder - Flauta Doce Soprano](https://blendswap.com/blend/3641), by gidenilson, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We gave it other materials and fewer triangles, and the holes of the German fingering: the fourth is wider and the fifth narrower.
- **The sound of the guide** (`teacher/voice.mp3`, `teacher/line.mp3`) is that of a real baroque soprano, of the [Versilian Community Sample Library](https://versilian-studios.com/vcsl/), in the public domain (CC0).
