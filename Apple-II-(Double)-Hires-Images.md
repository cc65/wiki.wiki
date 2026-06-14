The `grid.c` program below generates an Apple II monochrome hires image file and an Apple //e monochrome double hires image file. It creates a simple monochrome grid to be used as source.

```
#include <stdio.h>
#include <stdbool.h>

bool  hgr_source[192][280];
bool dhgr_source[192][560];

unsigned char  hgr_target   [0x2000];
unsigned char dhgr_target[2][0x2000];

void grid(void) {
    for (int y = 0; y < 192; y += 10) {

        for (int x = 0; x < 280; x += 10) {
            hgr_source[y][x] = true;
        }

        for (int x = 0; x < 560; x += 20) {
            dhgr_source[y][x] = true;
        }
    }

    for (int i = 0; i < 192; i++) {
        hgr_source [i][i    ] = true;
        dhgr_source[i][i * 2] = true;
    }
}

int offset(int y) {
    return (y & 0b00000111) << 10 | 
           (y & 0b00111000) <<  4 |
           (y & 0b11000000) >>  1 |
           (y & 0b11000000) >>  3;
}

void main(void) {
    grid();

    for (int y = 0; y < 192; y++) {
        int line = offset(y);

        for (int x = 0; x < 280; x++) {
            if (hgr_source[y][x]) {
                hgr_target[line + x / 7] |= 1 << x % 7;
            }
        }

        for (int x = 0; x < 560; x++) {
            if (dhgr_source[y][x]) {
                dhgr_target[(x / 7) % 2][line + (x / 7) / 2] |= 1 << x % 7;
            }
        }
    }

    FILE *file;

    file = fopen("grid.hgr", "wb");
    fwrite(hgr_target, sizeof(hgr_target), 1, file);
    fclose(file);

    file = fopen("grid.dhgr", "wb");
    fwrite(dhgr_target, sizeof(dhgr_target), 1, file);
    fclose(file);
}
```

The `showc.c` program below displays the two image file generated with the code above. It shows how to make use of the 4 lines of text at the bottom of the Apple II graphics display.

```
#include <conio.h>
#include <fcntl.h>
#include <unistd.h>
#include <string.h>
#include <peekpoke.h>

void show_hgr(char *name) {
    int file;

    clrscr();
    bzero((void*)0x2000, 0x2000);   // Clear hires screen page 1
    POKE(0xC054, 0);                // Display page 1
    POKE(0xC057, 0);                // Hires graphics
    POKE(0xC050, 0);                // Graphics (do last to avoid flicker)

    POKE(0xC053, 0);                // Bottom text overlay on
    cputsxy(15, 21, name);
    cgetc();

    file = open(name, O_RDONLY);
    read(file, (void*)0x2000, 0x2000);
    close(file);
    cgetc();

    POKE(0xC052, 0);                // Bottom text overlay off
    cgetc();

    clrscr();
    POKE(0xC051, 0);                // Text
    POKE(0xC056, 0);                // Lores graphics to have subsequent bank select exclude hires screen
}

void show_dhgr(char *name) {
    int file;

    videomode(VIDEOMODE_80COL);     // Double density display
    clrscr();
    POKE(0xC057, 0);                // Hires graphics to have bank select include hires screen
    POKE(0xC055, 0);                // Select bank 1 (not display page 2)
    bzero((void*)0x2000, 0x2000);   // Clear hires screen page 1, bank 1
    POKE(0xC054, 0);                // Select bank 0 (not display page 1)
    bzero((void*)0x2000, 0x2000);   // Clear hires screen page 1, bank 0
    POKE(0xC05E, 0);                // Double density graphics
    POKE(0xC050, 0);                // Graphics (do last to avoid flicker)

    POKE(0xC053, 0);                // Bottom text overlay on
    cputsxy(30, 21, name);
    cgetc();

    file = open(name, O_RDONLY);
    POKE(0xC055, 0);                // Select bank 1 (comes first in file!)
    read(file, (void*)0x2000, 0x2000);
    POKE(0xC054, 0);                // Select bank 0 (comes second in file)
    read(file, (void*)0x2000, 0x2000);
    close(file);
    cgetc();

    POKE(0xC052, 0);                // Bottom text overlay off
    cgetc();

    videomode(VIDEOMODE_40COL);     // Single density display
    clrscr();
    POKE(0xC051, 0);                // Text
    POKE(0xC05F, 0);                // Single density graphics
    POKE(0xC056, 0);                // Lores graphics to have subsequent bank select exclude hires screen
}

void main(void) {
    show_hgr("grid.hgr");

    // Check ProDOS MACHID for 128kB which means that bank 1 for DHGR is present 
    if((PEEK(0xBF98) & 0b00110000) == 0b00110000) {
        show_dhgr("grid.dhgr");
    }
}
```

The shell script below builds the two programs and creates a disk image to demonstrate their usage.

``` 
set -x
gcc grid.c
./a.out
cl65 -t apple2 --start-addr 0x4000 show.c
cp template.po show.po
java -jar ac.jar -as show.po show         < show
java -jar ac.jar -p show.po grid.hgr BIN  < grid.hgr
java -jar ac.jar -p show.po grid.dhgr BIN < grid.dhgr
```