### Input:
**What information does the program need to start?
Shall the program request input from users? Make a case for your answer rather than simply give yes or no.**

I will have an interface that will ask the user for their music taste. The input will be a different music genre.

### Output:
**What does the program produce?
What the generated music might look like, e.g., figures, excel spreadsheet, plain text?**
    
The program will output a text file with the music notes using alphabet, octave, and pitch symbols

### Representation:
**How should the program represent notes? Some examples might include letters (C, D, E), numbers (music signal frequencies), strings (C4 quarter note).
How to capture/represent time duration of music notes?**

The output will be ABCDEFG. Octave will be +-1 from middle C. Then ^# or ^b for sharps and flats. For tempo it will have the number measure in the front then for the notes i will use period like .... to determine the beat. Notes that are played together will be grouped into ().


### Logic:
**How could the program decide what note comes next?
How does the program know when to terminate music generation?**

I will have a start time that increments with each beat it passes. So the total beat should always match the measure. Usually 4/4, 4 beats per measure. It will terminate when the notes are fully played out. I will have the program search for similar music using a database that the user has selected, and create a music sheet that is original by mixing similar songs. 

This is doable because I will only have letters, universal symbols, and numbers that are being output, so that the user can convert them into a Text file as well. An example of the output for Happy Birthday will be like D D E D G F^#.

### Extensions:
**What are blockers for generating a longer piece of music?**

File size, Processing Power, and user error.
