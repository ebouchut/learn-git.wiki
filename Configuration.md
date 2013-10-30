# Configuration

__TODO__:  Presentation
  
## Say git who you are
First thing first, you need to tell git who you are. 
But you only need to do this _once_, so that it remembers 
and uses this afterwards anytime it needs your name and email,
like for instance when you commit.

    git config --global user.name  'Marthy Mc Fly'
    git config --global user.email marty@bttf.com


## Colour
Switching to colour mode really pays off when you are staring at the output 
of git status all day long.

    git config --global color.ui true


## More
To read more about git's configuration:

* [Pro Git][progit_config]
* [Git Immersion][gitimmersion_config]



[progit_config]: http://progit.org/book/ch1-5.html "Pro Git Configuration"
[gitimmersion_config]: http://gitimmersion.com/lab_01.html "Git immersion Config"
