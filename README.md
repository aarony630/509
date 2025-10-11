### Input:
**What information does the program need to start?
Shall the program request input from users? Make a case for your answer rather than simply give yes or no.**

    a. I will have a interface that will ask the user for thier music taste. The input will be different music genre

### Output:
**What does the program produce?
What the generated music might look like, e.g., figures, excel spreadsheet, plain text?**
    
    a. The program will output a text file with the music notes using alphabet, octave and pitch symbles

### Representation:
**How should the program represent notes? Some examples might include letters (C, D, E), numbers (music signal frequencies), strings (C4 quarter note).
How to capture/represent time duration of music notes?**

    a. The output will be ABCDEFG, Octive will be +-1 from middle C. Then ^# or ^b for sharps and flats. For tempo it will have the number measure in the front then for the notes i will use period like .... to determine the beat. 


### Logic:
**How could the program decide what note comes next?
How does the program know when to terminate music generation?**

    a. I will have a start time that increment with each beat it passes. So total beat should always match with the measure. Usally 4/4, 4 beats per measure. It will terminate when the notes are fully played out. I will have the program search simular music using a database that the user have selected and create a music sheet that is origial by mixing simular songs. 

### Extensions:
**What are blockers for generating longer piece of music?**

    a. File size, Processing Power, user error.