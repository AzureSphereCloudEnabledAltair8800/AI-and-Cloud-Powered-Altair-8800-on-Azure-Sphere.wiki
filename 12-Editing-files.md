# Editing files

The Altair emulator includes the [MicroPro Word-Master](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/Word-Master_Manual.pdf) text editor for editing documents and source code. Word-Master was advanced for its day, but by today's standards, not the most user-friendly. It's easier to edit files including Assembly, C, and BASIC code on your computer using [Visual Studio Code](https://code.visualstudio.com/), and then copy the file to the Altair filesystem using the CP/M CopyX program.

## Copying files to the Altair emulator

You can copy files to the Altair filesystem from a web server. The easiest way to serve files is with Visual Studio Code and the [Visual Code Live Server (Five Server) extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer). The beauty of using Visual Studio Code is you can both edit files and web share the files with the Altair emulator.

Follow these steps to copy files to the Altair filesystem.

1. Install [Visual Studio Code](https://code.visualstudio.com/).
1. Install the [Visual Code Live Server (Five Server) extension](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer).
1. Create a **CopyX** folder on your computer. This folder will contain the files to be copied to the Altair emulator filesystem.
1. Open the **CopyX** folder with Visual Studio Code
1. From Visual Studio Code, create a file named **HELLO.BAS** in the **CopyX** folder.
    > Note. The filename **MUST** be all **CAPITAL LETTERS**. The Altair CP/M filesystem uses all CAPITAL LETTERS for filenames. If you don't name the file with capital letters the file will not be found or copied to the Altair filesystem. The CP/M filesystem limits filenames to eight characters, followed by a three-character extension, for example, FILENAME.TXT.
1. Copy the following code (including the ending blank line) to HELLO.BAS. Note that BASIC applications need to end with a blank line.

    ```basic
    10 print "Hello, world!"

    ```

1. Save the **HELLO.BAS** file.
1. Start the Live Server extension. Select **Go Live** from the Visual Studio taskbar.

    ![The image shows where the Live Share option in on the VS Code taskbar](./media/select-live-share.png)

    The HTTP server starts and lists the local and network addresses for the web server. The following is an example of the addresses listed when you start Live Share.

    ```text
    Five Server running at:
    > Local:    http://localhost:5555
    > Network:  http://192.168.1.209:5555
    > Network:  http://10.211.55.2:5555
    > Network:  http://10.37.129.2:5555
    ```

    If you are running the Altair emulator on your desktop computer, then use the **Local** address. If you are running the Altair emulator on a remote computer, then use the **Network** address that corresponds to your network subnet. Your network subnet will likely start with **192.168.1**.

## Configure the Altair emulator CopyXUrl web server URL

Follow these steps to configure the Altair emulator CopyX web server URL.

1. Stop the Altair Docker container. From a terminal window, run the following command.

    ```bash
    docker stop altair8800
    ```

1. Open the **~/altair.env** file. Use your preferred text editor, on a Raspberry Pi, use **nano** to edit the file.
1. Update the **COPYX_URL** key with the IP Address of your Live Share web server. For example:

    ```env
    ID_SCOPE=
    DEVICE_ID=
    DERIVED_KEY=
    OPEN_WEATHER_MAP_API_KEY=
    COPYX_URL=http://192.168.1.209:5555
    TZ=Australia/Sydney
    ```
1. Save the **~/altair.env** file.
1. Start the Altair Docker container.
1. From the Altair web terminal, connect to the Altair.
1. From the CP/M command prompt, run the following command:

    ```cpm
    copyx HELLO.BAS
    ```

1. From the CP/M command prompt, run the following command to list the contents of the file.

    ```cpm
    type HELLO.BAS
    ```

1. From the CP/M command prompt, run the *HELLO.BAS* application.

    ```cpm
    mbasic hello
    ```

## Get started with the Word-Master text editor

It is recommended to use Visual Studio Code and the CP/M **copyx** program to edit files and then copy them to the Altair filesystem. But for real retrocomputing diehards, the CP/M disk image includes the Word-Master text editor. To use Word-Master, you must switch the web terminal to character input mode.

To switch between line input mode and character input mode, select **Ctrl+L**. When you're finished with Word-Master, switch back to line input mode. Line input mode is a more efficient way for the web terminal to communicate with the Altair emulator.

![Screenshot of Altair running the Word-Master text editor.](media/word-master-character-mode.png)

For more information, view the [Word-Master user's guide](https://github.com/AzureSphereCloudEnabledAltair8800/Altair8800.manuals/blob/master/Word-Master_Manual.pdf?azure-portal=true).

The following table lists the Ctrl characters that Word-Master uses. This list is sourced from the [Experiencing the Altair 8800](https://glasstty.com/?p=1235) blog.

```text
VIDEO MODE SUMMARY

^O   INSERTION ON/OFF           RUB  DELETE CHR LEFT
^S   CURSOR LEFT CHAR           ^G   DELETE CHR RIGHT
^D   CURSOR RIGHT CHAR          ^\   DELETE WORD LEFT
^A   CURSOR LEFT WORD           ^T   DELETE WORD RIGHT
^F   CURSOR RIGHT WORD          ^U   DELETE LINE LEFT
^Q   CURSOR RIGHT TAB           ^K   DELETE LINE RIGHT
^E   CURSOR UP LINE             ^Y   DELETE WHOLE LINE
^X   CURSOR DOWN LINE           ^I   PUT TAB IN FILE
^^   CURSOR TOP/BOT SCREEN      ^N   PUT CRLF IN FILE
^B   CURSOR RIGHT/LEFT LINE     ^@   DO NEXT CHR 4X
^W   FILE DOWN 1 LINE           ^P   NEXT CHR IN FILE
^Z   FILE UP 1 LINE             ^V   NEXT CHR(S) TO VIDEO
^R   FILE DOWN SCREEN           ESC  EXIT VIDEO MODE
^C   FILE UP SCREEN             ^J   DISPLAY THIS

```

In character input mode, the following keyboard mappings will improve your editing experience:

```text
Keyboard key            Word-Master Ctrl Sequence
----------------------------------------------
Insert                  ^O   INSERTION ON/OFF
Delete                  ^G   DELETE CHR RIGHT
Cursor Left             ^S   CURSOR LEFT CHAR
Cursor Right            ^D   CURSOR RIGHT CHAR
Cursor Up               ^E   CURSOR UP LINE
Cursor Down             ^X   CURSOR DOWN LINE
```

## The CopyX application

The COPYX.C application was initially written using the Word-Master text editor. When it was working sufficiently well, the application was further refined using Visual Studio Code. CopyX was used to copy the update COPYX.C file back to the Altair emulator filesystem where it was compiled, linked, and tested.

Like the HW.C application, the CopyX application uses Intel 8080 IO Port instructions. The Intel 8080 output port 33 is used to set the filename to be copied, input port 33 is used to copy the file, byte by byte, to the Altair filesystem.

```c

#include <stdio.h>

FILE *fp_output;

main(argc, argv) char **argv;
{
    if (argc != 2) {
        printf("Usage: copyx filename\n");
        exit();
    }

    int filename_len;
    filename_len = strlen(argv[1]);

    /* Filename length max 8 + . + 3 char extension FILENAME.TXT */
    if (filename_len > 12) {
        printf("Invalid filename. Too long!\n");
        exit();
    }

    if ((fp_output = fopen(argv[1], "w")) == NULL) {
        printf("Failed to open %s\n", argv[1]);
        exit();
    }

    /* Sets the filename to be copied with i8080 port 33 */
    set_filename(argv[1], filename_len);

    /* copies file byte stream from i8080 port 33 */
    copy_file();

    fclose(fp_output);
}

/* Sets the filename to be copied with i8080 port 33 */
int set_filename(filename, len)
char *filename; int len;
{
    int c;
    for (c = 0; c < len; c++) {
        outp(33, filename[c]);
    }
    outp(33, 0);
}

/* copies file byte stream from i8080 port 33 */
void copy_file()
{
    char ch;

    /* Wait for the HTTP GET request to complete and file is loaded */
    /* End of file flag goes low when file is ready to copy */
    while((ch = inp(33)) == 1){}

    /* While not end of file read in next byte */
    while ((ch = inp(33)) == 0) {
       fputc(inp(201), fp_output);
    }
}
```
