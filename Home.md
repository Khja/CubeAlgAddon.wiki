## Welcome to the LLCubeAlgorithms Addon wiki!
Here's a quick step by step guide on how to use the Addon.

# Installation

Open Anki, go to Tools -> Add-ons -> Get Add-ons... and copy and past the code found [here](https://ankiweb.net/shared/info/1296750384).
Then restart Anki. If everything's correct, when installed there will be a new Note Type called "LL Cube Algorithm (2.1)".

# Usage
First off, add a new card to your algorithm deck. Change the type to "LL Cube Algorithm 2.1".
There are four Algorithm fields, one for each AUF, which is based on the orientation of the first Algorithm. The first field must be filled, the others are optional. 

Note: in the following text all fields will be written in this style: _Field_


### Setting up algorithms

If you just want to set up one algorithm, just paste it or write it in the _Algorithm_. After that, choose which AUFs you would like to learn recognising and write something (whatever really, a letter is enough) in the respective fields (_U_, _U'_, _U2_). This will generate up to four cards depending on how many you have chosen.

### Different algorithms for other AUFs

If you want for example learn a 2-gen U perm for when the cycle happens in the back and one when it happens in the front, just paste the algorithms in the _Algorithm_ and _U2 Algorithm_. Then make sure you write something (whatever really, a letter is enough) in the _U2_. This tells the program to generate a card using the alg in the _Algorithm_ and one for the alg in the _U2 Algorithm_. If you want to generate also the other AUF, without specific algs (i.e. you want to learn the _Algorithm_ alg with correct AUF), just write something in the other fields (_U_, _U'_).

### Scramble

Until now, if you click on the "Cards..." button, you can't see anything, because the _ScrambleSize_ is empty. If you'd like to take a quick look, just write "0" in it. 

The _Scramble_ is used to scramble up the cube before the reverse of the algorithm is applied. For example, if you want to learn to recognise COLL, you might want to randomise the edges, so that it feels realistic. This can be done by simply pasting some EPLLs in the _Scramble_, each one separated by a double backslash (" // "). The _ScrambleSize_ tells the program how many random moves/algorithms in _Scramble_ the program must do before applying the reverse algorithm. Set a value between 1 and 10 (or more if you really need to).

### Colour neutrality

You can set which colours you want to see as the U face colour in the _Neutrality_. Each colour is represented by it's first capital letter (White: "W", Yellow: "Y", etc.) and should be separated by a double backslash (" // "). For example, if you want to have only white and yellow, you would have to write: "W // Y". If you wanted red, green and blue, you'd have to write: "R // G // B". Full colour neutrality is thus "W // Y // O // R // G // B" (can be in any order you like).

### Notes

To make sure everything works correctly, please delete any whitespace on the end of the algorithms. 

E.g. "R U R' U R U2 R'" works fine, but "R U R' U R U2 R' " doesn't perform the last R'

M, E and S moves are currently not supported. Soon they will be.


# Customisation

Click "Cards..." to open the editor. In the "Styling" section you can change some graphical values. 

There are the six colours (R, O, W, Y, G, B) which can be changed to your preferred ones. Please note that the colour scheme is the default one (R, W, G are opposite respectively to O, Y, B; G is on the F face, W on U, R on R). They are hexadecimal RGB colours.

"thickness" is the thickness of the black lines of the cube.

"size" is the size of the cube, i.e. how big it is on your screen, not which cube it is (2x2, 3x3x, 4x4, etc).
