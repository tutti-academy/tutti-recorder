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
- **Lessons about the recorder itself**: how to hold it, how much air it wants, how to dry it, and the fingers of each note, with the drawing, the sound, and the microphone to see whether it comes out.
- **Lessons about music**: long and short, the staff, the dot, what to do with a hard bar, playing for somebody.
- **By ear**: he plays and you give it back, or he asks and you answer.
- One piece of advice for each song.

The songs and their accompaniment come with the app, because they are for any instrument.

## How it is made

```
library.txt          who makes the library, its name and its licence
teacher/             Bruno
   teacher.json      his instrument, his course, his lessons and what he says
   es.json           the same in Spanish
   ….webp            his drawings
   voice.mp3         a few notes, for the guide of the app
library.py           checks it all and turns it into what the app reads
```

To build it you only need Python 3.10 or later: `python library.py build`, and `python library.py try` to try it in the app before publishing it. When a change reaches the branch `main`, GitHub publishes it by itself.

## Help us

We do not teach the recorder, and it shows in places. **[What is missing](TODO.md)** says where somebody who does can do the most good: nobody has to know how to program.

[Make a teacher](https://github.com/tutti-academy/tutti-academy.github.io/blob/master/docs/make-a-teacher.md) explains every file.
