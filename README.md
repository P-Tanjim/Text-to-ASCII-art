# ASCII Art Generator
This repository contains a Python script that generates large, stylized representations of alphabet letters (A–Z) using ASCII art. Each letter is printed with creative spacing and structure to visually represent the character on the console.

## How It Works
When you run the script, it prompts you to enter a name or word, and then prints each character using custom ASCII art functions. Every character from A to Z has its own dedicated rendering function.

## How to Run
Make sure you have Python installed, then run the script like this:
```
python Text-to-ASCII-art.py

```

Or replace Text-to-ASCII-art.py with your actual file name if it's different.

## Android APK

You can run this project directly on an Android device without modifying the core Python script.

**Direct Download**
- **[Download Text-to-ASCII-Art.apk](https://github.com/P-Tanjim/Text-to-ASCII-art/raw/main/Android%20apk%20download/Text-to-ASCII-Art.apk)**

Install the downloaded APK on your Android device (enable **Install from unknown sources** if prompted).

**Build Manually via GitHub Actions**
1. Go to the **Actions** tab in this repository.
2. Select **Build Android APK** from the left sidebar.
3. Click **Run workflow** to build a fresh APK and automatically replace the file in `Android apk download/`.

## Project Structure
The script includes:

* A function for each letter from A to Z (e.g., print_A(), print_B(), ... print_Z()).

* A main loop that takes a string input from the user and prints each character's ASCII representation (side by side) and (line by line).

* Line breaks between each character for better visual separation.

This structure makes it easy to expand or customize how characters are displayed.

## Example Output
Here’s what you might see when you input the word TANJIM:
```
markdown

tttttttttttttttttttttttttttttt               aaa                nnnnnnnn           nnnn                 jjjjj  iiiiiiiiiiiiiiiiiiiiiiiii  mmmmmm                      mmmmmm  
tttttttttttttttttttttttttttttt              aaaaa               nnnn nnnn          nnnn                 jjjjj  iiiiiiiiiiiiiiiiiiiiiiiii  mmm mmm                    mmm mmm  
tttttttttttttttttttttttttttttt             aaaaaaa              nnnn  nnnn         nnnn                 jjjjj             iiii            mmm  mmm                  mmm  mmm  
            tttttt                        aa   aaaa             nnnn   nnnn        nnnn                 jjjjj             iiii            mmm   mmm                mmm   mmm  
            tttttt                       aa     aaaa            nnnn    nnnn       nnnn                 jjjjj             iiii            mmm    mmm              mmm    mmm  
            tttttt                      aa       aaaa           nnnn     nnnn      nnnn                 jjjjj             iiii            mmm     mmm            mmm     mmm  
            tttttt                     aa         aaaa          nnnn      nnnn     nnnn                 jjjjj             iiii            mmm      mmm          mmm      mmm  
            tttttt                    aaaaaaaaaaaaaaaaa         nnnn       nnnn    nnnn                 jjjjj             iiii            mmm       mmm        mmm       mmm  
            tttttt                   aa             aaaa        nnnn        nnnn   nnnn  jjjjjjjj       jjjjj             iiii            mmm        mmm      mmm        mmm  
            tttttt                  aa               aaaa       nnnn         nnnn  nnnn   jjjjjjj       jjjj              iiii            mmm         mmm    mmm         mmm  
            tttttt                 aa                 aaaa      nnnn          nnnn nnnn    jjjjjj       jjj    iiiiiiiiiiiiiiiiiiiiiiiii  mmm          mmm  mmm          mmm  
            tttttt                aaaa               aaaaaaa    nnnn           nnnnnnnn      jjjjjjjjjjjjj     iiiiiiiiiiiiiiiiiiiiiiiii  mmm           mmmmmm           mmm  

tttttttttttttttttttttttttttttt
tttttttttttttttttttttttttttttt
tttttttttttttttttttttttttttttt
            tttttt
            tttttt
            tttttt
            tttttt
            tttttt
            tttttt
            tttttt
            tttttt
            tttttt

              a
             aaa
            aaaaa
           aaaaaaa
          aa   aaaa
         aa     aaaa
        aa       aaaa
       aa         aaaa        
      aaaaaaaaaaaaaaaaa       
     aa             aaaa     
    aa               aaaa    
   aa                 aaaa   
  aaaa               aaaaaaa

nnnnnnnn           nnnn
nnnn nnnn          nnnn
nnnn  nnnn         nnnn
nnnn   nnnn        nnnn
nnnn    nnnn       nnnn
nnnn     nnnn      nnnn
nnnn      nnnn     nnnn
nnnn       nnnn    nnnn
nnnn        nnnn   nnnn
nnnn         nnnn  nnnn
nnnn          nnnn nnnn
nnnn           nnnnnnnn

               jjjjj
               jjjjj
               jjjjj
               jjjjj
               jjjjj
               jjjjj
               jjjjj
               jjjjj
jjjjjjjj       jjjjj
 jjjjjjj       jjjj
  jjjjjj       jjj
    jjjjjjjjjjjjj

iiiiiiiiiiiiiiiiiiiiiiiii
iiiiiiiiiiiiiiiiiiiiiiiii
           iiii
           iiii
           iiii
           iiii
           iiii
           iiii
           iiii
           iiii
iiiiiiiiiiiiiiiiiiiiiiiii
iiiiiiiiiiiiiiiiiiiiiiiii

mmmmmmmm                      mmmmmmmm
mmmm mmmm                    mmmm mmmm
mmmm  mmmm                  mmmm  mmmm
mmmm   mmmm                mmmm   mmmm
mmmm    mmmm              mmmm    mmmm
mmmm     mmmm            mmmm     mmmm
mmmm      mmmm          mmmm      mmmm
mmmm       mmmm        mmmm       mmmm
mmmm        mmmm      mmmm        mmmm
mmmm         mmmm    mmmm         mmmm
mmmm          mmmm  mmmm          mmmm
mmmm           mmmmmmmm           mmmm
```

## Features
* Full alphabet coverage (A–Z)

* Horizontal and Vertical Print

* Clean line breaks between characters

* Easy to customize fonts per letter

* Each function can be edited independently

## Installation and Setup
1. Clone this repository:
```

git clone https://github.com/P-Tanjim/Text-to-ASCII-art.git
```
2. Navigate to the folder:
```
cd Text-to-ASCII-art
```
3. Run the script:
```
python Text-to-ASCII-art.py
```
## Contributions
You're welcome to improve or expand the project! Some ideas:

* Add numbers (0–9)

* Add symbols (e.g., !, ?, #)

* Create stylized fonts/themes

Feel free to fork, open issues, or submit pull requests.

## License
This project is licensed under the MIT License.
