## Issues that need changes in LaTeX files
### Colors ([MWE](URL))
You can use custom colors in LaTeX using color o xcolor packages. Both packages provide a common set of commands for color manipulation, but xcolor is more flexible and supports a larger number of color models, so is the recommended approach. [[Using colors in LaTeX](https://www.overleaf.com/learn/latex/Using_colors_in_LaTeX)]

Normally, to change the color of a text you can use \color or \textcolor commands. The problem is that tex4ht doesn't support \color command, so you need to use \textcolor.

Ex.: Instead of using `\color{red} some text`, you should use `\textcolor{red}{some text}`.

PDF
<img src="https://github.com/Manky0/Bootor/assets/49418863/3465e266-a68a-49f8-b3be-a5b77b4c8eda" width="300">

HTML
<img src="https://github.com/Manky0/Bootor/assets/49418863/6b7b9c28-28ea-4d08-81ba-60043104ee9e" width="300">



### Multiple line math equations

When using multiline math equations like

* bmatrix
* cases
* array

You need to insert a line break before the last line of the equation using \\\ (two backslashes), otherwise this last line will not be rendered in the HTML output from make4ht.

PDF
<img src="https://github.com/Manky0/Bootor/assets/49418863/8ebfccf6-23e2-4659-b7d1-254fa105914f" height="200">

HTML
<img src="https://github.com/Manky0/Bootor/assets/49418863/5755b9a8-f674-441c-a213-a43fd0d7b218" height="200">


### Math input errors (many specific cases)
#### Sometimes fbox can generate an math error
Use \boxed instead of \fbox

#### Phantom doesn't work in make4ht
Using \phantom directly with make4ht give us an "math input error", to avoid this you should use some package like ifpdf.

Ex.: Instead of using `\phantom{=}` use `\ifpdf \phantom{=} \else \fbox{\phantom{=}} \fi`.

PDF
<img src="https://github.com/lasseufpa/DSP-Python-Matlab-Octave-Book/assets/49418863/82915c02-4ac8-4140-bb58-8ee852bb0fff" height="200">

HTML
<img src="https://github.com/lasseufpa/DSP-Python-Matlab-Octave-Book/assets/49418863/dd364699-77ec-487c-8c4a-8143dbe7807e" height="200">

#### 

## Configuration issues
#### If using amsmath, mathtools or similar packages
Tex4ht MathML code has an error when you use tools like that with MathML. [[Awnser by michal.h21](https://tex.stackexchange.com/questions/701917/make4ht-math-input-error-when-using-amsmath)].

You can include [this configuration](https://github.com/lasseufpa/DSP-Python-Matlab-Octave-Book/blob/main/MWEs/MathInputErrorConfig/make4ht.cfg) in the make4ht configuration file to fix it.

#### Figures size
#### Tables width and position 


## Still working in a solution to issue
* Exercises (custom lists in latex)
* Subfigures (deprecated: https://ctan.org/pkg/subfigure?lang=en)
* Math line breaks (still not supported by Mathjax https://tex.stackexchange.com/questions/702447/make4ht-compiled-html-math-doesnt-justify-with-text)
* algorithm bad formatting (algorithm2e package)
* texorpdfstring duplicating text
* hyperlinks not hyperlinking