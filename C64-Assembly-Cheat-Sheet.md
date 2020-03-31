Random notes and examples written down while learning the C64 assembly. Code snippets given in [Acme](https://sourceforge.net/projects/acme-crossass/) cross-assembler syntax.

#### Contents

- [Memory Map](#memory-map)
- [Color Codes](#colors)
- [Bit Masking](#bit-masking)
- [Interrupts](#interrupts)
- [Music](#playing-music)
- [Bitmap Graphics](#bitmap-graphics)
- [Character Sets](#character-sets)
- [Sprites](#sprites)

## Memory and Registers

Some important memory locations/registers.

|Dec     |Hex      |Size (b) |Description
|---     |---      |---      |---
|1024    |$0400    |1024     |Screen character memory (default bank)
|2048    |$0801    |38911    |BASIC memory
|4096    |$1000    |         |Most SID tunes are loaded here
|49152   |$c000    |4096     |Free machine language memory
|53265   |$d011    |1        |VIC-II Control Register 1 (bitmap/color modes, Y scroll)
|53266   |$d012    |1        |Current raster line
|53270   |$d016    |1        |VIC-II Control Register 2 (bitmap/color modes, X scroll)
|53272   |$d018	   |1        |VIC-II Memory Pointer (character set & bitmap locations)
|53273   |$d019    |1        |Interrupt Status Register
|53274   |$d01a    |1        |Interrupt Control Register (bit 1 = raster)
|53280   |$d020    |1        |Border color
|53281   |$d021    |1        |Background color
|55296   |$d800    |1024     |Screen character color


## Zeropage

- The first 256 Bytes of [memory](#memory-and-registers)
- Faster fetching and storing from/to these addresses
- Indirect-Indexed addressing mode
- Unused registers: $0002, $00fb - $00fe

## Colors

| Color         |Dec    |Hex    | Color         |Dec    |Hex
|---            |---    |---    |---            |---    |---
|Black          |0      |$00    |Orange         |8      |$08
|White          |1      |$01    |Brown          |9      |$09
|Red            |2      |$02    |Pink           |10     |$0a
|Cyan           |3      |$03    |Dark Grey      |11     |$0b
|Purple         |4      |$04    |Grey           |12     |$0c
|Green          |5      |$05    |Light Green    |13     |$0d
|Blue           |6      |$06    |Light Blue     |14     |$0e
|Yellow         |7      |$07    |Light Grey     |15     |$0f


## Bit Masking

Each byte/register in memory has 8 bits, thus holding a value within range of 0 and 255. Logical operators can be used to turn individual bits on/off without altering the others.

- `AND` to turn bits off (0)
- `OR` to turn bits on (1)

Each bit has a place value much like in decimal (ones, tens, hundreds etc):

    Bit#       7   6   5   4   3   2   1   0
    ----------------------------------------
    Value    128  64  32  16   8   4   2   1  (sum = 255)

Mask value is determined by adding or subtracting the place values:

|Place values   |Dec  |Hex  |Bit mask
|---            |---  |---  |---
|4 + 16 =       |20   |$14  |%00010100
|255 - 4 - 16 = |235  |$eb  |%11101011

For example, set bit 3 of $d016 to 0 (i.e. enable 38 column mode):

    lda $d016   ; read current register value
    and #$f7    ; mask with $f7 (255 - 8 = 247 = $f7 = %11110111)
    sta $d018   ; set masked value

## Interrupts

- https://www.c64-wiki.com/wiki/Raster_interrupt
- https://codebase64.pokefinder.org/doku.php?id=base:double_irq_explained

### Raster Beam Interrupt

    * = $c000
        jsr irq_setup
        ; infinite loop
        jmp *

    irq_setup
        ; disable interrupts
        sei

        ; this is a good place to run some init routines

        ; disable CIA timer interrupts ($7f = %01111111)
        ldy #$7f
        sty $dc0d
        sty $dd0d
        ; cancel all queued IRQs
        lda $dc0d
        lda $dd0d

        ; enable IRQs by raster beam
        lda #$01
        sta $d01a

        ; insert custom routine to IRQ vector
        lda #<irq_routine
        ldx #>irq_routine
        sta $314
        stx $315

        ; trigger interrupts at line 0
        lda #$00
        sta $d012
        ; reset 9th bit of $d012 at $d011
        lda $d011
        and #$7f
        sta $d011

        ; enable IRQs and return
        cli
        rts

    irq_routine
        ; acknowledge IRQ
        dec $d019

        ; flash border for demo
        inc $d020

        ; Jump to Kernal's standard interrupt routine
        ; to handle keyboard scan, cursor display etc.
        ; To skip system routines, jump to $ea81 (faster).
        jsr $ea31


### Multiple Interrupts

    * = $c000
        jsr irq_setup
        jmp *

    ; the usual raster interrupt setup
    irq_setup
        sei
        ldy #$7f
        sty $dc0d
        sty $dd0d
        lda $dc0d
        lda $dd0d
        lda #$01
        sta $d01a

        ; insert first custom irq routine
        lda #<interrupt1
        ldx #>interrupt1
        sta $314
        stx $315

        ; trigger first interrupt at line 0
        lda #$00
        sta $d012
        lda $d011
        and #$7f
        sta $d011

        cli
        rts

    interrupt1
        ; ack IRQ
        dec $d019

        ; set black border
        lda #$00
        sta $d020

        ; setup second interrupt
        lda #<interrupt2
        ldx #>interrupt2
        sta $314
        stx $315

        ; trigger interrupt at line $99
        lda #$99
        sta $d012
        lda $d011
        and #$7f
        sta $d011

        jsr $ea81

     interrupt2
        ; ack IRQ
        dec $d019

        ; set white border
        lda #$01
        sta $d020

        ; setup interrupt1 again
        lda #<interrupt1
        ldx #>interrupt1
        sta $314
        stx $315

        ; trigger interrupt at line $00
        lda #$00
        sta $d012
        lda $d011
        and #$7f
        sta $d011

        jsr $ea81


## Music

Load .sid file to it's load address (header excluded), reset registers and jump to init address, then call play address on every screen refresh.

    * = c000
        sid_load_address = $1000      ; use a player/tool to discover the addresses
        sid_init_address = $1000      ; .. or see the page where you downloaded it
        sid_play_address = $1003
        jsr sid_init
        jsr irq_init                  ; interrupt setup omitted!
        jmp *

    ; reset registers to 0, a-register also controls which sub-tune to init
    sid_init
        lda #$00
        tax
        tay
        jsr sid_init_address
        rts

    ; jump here from the interrupt, once per screen refresh
    irq_music
        dec $d019
        jsr sid_play_address
        jmp $ea81

    ;; finally, load file exluding the header
    ;; PSID header length = $7c, +2 for load address
    * = sid_load_address
        !bin "tune.sid",,$7c+2


## Bitmap Graphics

- Bit 5 of `$d011` sets bitmap graphics mode on/off (0 = text, 1 = bitmap)
- Bit 4 of `$d016` sets the multicolor mode on/off (0 = single color, 1 = multicolor)
- Bits 4-7 of `$d018` determine the start address of screen memory. These bits can hold a value from 0 to 15 which stands for the memory offset in 1K increments (e.g. `%0001` sets the default location `$0400`)
- Video bank is selected by bits 0-1 of `$dd00` (%11 = bank 0, %10 = bank 1, %01 = bank 2, %00 = bank 3)
- Video memory addressing is always relative to current video bank. For example when using the bank 2, the screen ram is located at $4400 (default $0400 + bank offset $4000).
- _Notice: character set cannot be located in banks 1 and 3_

### Multicolor/Koala

    bitmap_data     = $6000
    charmem_data    = $7f40
    colormem_data   = $8328
    background_data = $8710

    ;; load bitmap to $6000 ($4000 + $2000 for Koala pics in bank 2), skipping the 2-byte header.
    * = bitmap_data
        !bin "bitmap.kla",,$02

    * = $c000
        lda background_data
        sta $d020
        sta $d021
        ldx #$00 ; loop index
    copy_loop
        lda bitmap_data,x
        sta screen_mem,x
        ...                    ; repeat the above 4 * 256 chunks (bitmap_data+256,x etc)
        lda bitmap_color,x
        sta $d800,x            ; color mem is always $d800 regardless of video bank
        inx
        bne copy_loop

        lda #$18               ; configure screen and bitmap locations, relative to current bank.
        sta $d018              ; $18 = 24, because 24 * 1024 = 24576 = $6000

        lda #$b3               ; turn on bitmap graphics
        sta $d011

        lda #$18               ; turn on multicolor graphics
        sta $d016

        lda $dd00              ; switch to video bank 1
        and #$fc               ; #$03 = $0000-$3FFF, #$02 = $4000-$7FFF
        ora #$02               ; #$01 = $8000-$BFFF, #$00 = $C000-$FFFF
        sta $dd00

        jmp *                  ; eternal loop


## Character Sets

- Character size: 8 * 8 bit matrix = 8 bytes.
- Character set size: 8 bytes * 256 chars = 2048 bytes.
- Charset location is controlled by bits 1-3 of `$d018`. These bits can hold a value from 0 to 7 which represents the memory location in jumps of $0800 (2048), starting from $0000. Hence, the possible charset locations in default bank are: $0000, $0800, $1000, $1800, $2000, $2800, $3000 and $3800.

### Using Custom Charset

    ; load character set to $3800
    * = $3800
        !bin "mycharset.chr"

    ; configure charset location
    * = $c000
        lda $d018      ; Read current value of $d018
        ora #$0e       ; mask with %00001110 (%111 = $7 in bits 1-3, 7 * 2048 = 14336 = $3800)
        sta $d018

### Using 1x2 Charset

    ; load character set to $3000
    * = $3000
        !bin "mycharset.chr"

    * = $c000
        ; configure charset location to $3000
        lda $d018
        and #$f1        ; mask with %11110001 to zero the bits 1-3
        ora #$0c        ; mask with %00001100 to set $06 in bits 1-3 (%110 = $06, $06 * $0800 = $3000)
        sta $d018
        ldx #$00
    loop
        ; write text on two lines using top/bottom chars
        lda text,x      ; read char code from "text"
        sta $0400,x     ; put char code in screen mem (first half)
        ora #$40        ; mask char code with bottom parts offset (64 in this charset)
        sta $0440,x     ; put bottom char code on the next line (second half)
        inx
        cpx #$06
        bne loop
        jsr *

    text
        !scr "foobar"


## Sprites

- The last 8 bytes of screen memory (`$07f8-$07ff`) are pointers to sprite shape locations, given as multiples of sprite size (64 bytes).
- Each bit of `$d015` controls the displaying of corresponding sprite (1 = visible)
- Each bit in `$d01c` controls the color mode of corresponding sprite (1 = multicolor)
- Registers `$d027-$d02e` control the main color of each sprite (multicolor & hires)
- Registers `$d025` and `$d026` define the extra colors in multicolor mode
- Sprite locations are set starting at `$d000`, two values (0-255) per sprite up to `$d00f`

For example,

    ;; load sprite data to $2000
    * = $2000
        !bin "sprite.bin"

    * = $c000
        ;; set location of sprite 0 to $2000 (128 * 64 = 8192 = $2000)
        lda #$80        ;; 128 in hex
        sta $07f8      

        ;; enable sprite 0
        lda #$01        ;; %00000001
        sta $d015

        ;; enable multicolor for sprite 0
        lda #$01        ;; %00000001
        sta $d01c

        ;; set location of sprite 0
        lda #$99
        sta $d000       ;; x = $99
        sta $d001       ;; y = $99 .. $d002 is the x of sprite 1 etc.

        ;; set sprite 0 main color to yellow
        lda #$07
        sta $d027

        ;; set multicolor 0 to black
        lda #$00
        sta $d025

        ;; set multicolor 1 to light gray
        lda #$0f
        sta $d026

        jmp *
