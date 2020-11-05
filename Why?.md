## A need for literate programming

A personal note.

I use Jupyter notebooks on a daily basis as a part of my PhD analysis. Until very recently, I was following the relatively standard approach of building a pure-Python package :package: which was imported into my notebooks :notebook:, such that the notebooks themselves remained simple and focused on analysis :microscope:. Inevitably, this meant that a large portion of my code was unable to leverage the rich and dynamic interface offered by Jupyter notebooks. I would write tests :ballot_box_with_check: in a separate directory, and example notebooks :question: in a notebooks directory, meaning that the tests, examples, and implementation were scattered across several locations. :astonished: 

When I read the description of the [`nbdev` repository](https://github.com/fastai/nbdev), I immediately realised that notebook-based literate programming would solve a problem that I hadn't even realised that I had :sparkles:. Putting the tests, examples, and code all in one place, with support for Markdown rendering and visualisations vastly improved the legibility and reproducibility of my code. :champagne: 

## Creating my own library
Although it was the feature-list of `nbdev` that enabled me to see the need for such a project, I decided early on that I wanted something that targets existing Python package writers. I didn't want the generated Python source code to vastly differ from the notebooks; I wanted it to be relatively easy to understand how the final package layout is mapped to by the source notebooks. :thinking: 

Additionally, I wanted to have as little runtime involvement as possible; in particular to avoid asking end-users of the package to install the entire `nbconvert` toolchain. :weight_lifting: 

Also, realistically, this kind of project is *fun* :)

###### This post may have been sponsored by emojis