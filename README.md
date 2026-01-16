## Setup instructions for Astro 9 

In the ``setup_instructions`` directory there are three screenshots with
instructions based on your operating system. (Note these are taken from a great
set of materials from [the Carpentries](https://carpentries.github.io/workshop-template/install_instructions/#python-1)
-- would highly reccomend if you want more
resources).Please follow these instructions to
download python on the computer you intend to use for this class. 

A few notes: 
1. If you have any choice of operating system, I would suggest you avoid
   windows. If that is only option we will definitely still find a way to make
   it work for you. 
2. You will need to download the ``astro9_environmnt.yml`` file, which you can
   do either from the same ``setup_instructions`` directory in this repository or from the original canvas announcement. 
3. If in the final steps the ``conda ...`` command is not working, try running
   ``bash`` first. 
4. The ``conda ... `` command that builds your environment can take a while ...
   up to 30 minutes. Be patient, have faith. If it takes more than an hour (with
   a decent internet connection) bring it to me and we'll take a look. 
5. If anything goes wrong, I will have office hours next week to troubleshoot
   installs. 

## Testing your install 

Open a terminal or miniconda launcher, and initialize our environment: 
```conda activate astro9``` 

Open a quick interactive python session: 
```ipython ```

Test an import, ideally a chonkier one: 
```import astropy ``` 

If the command completes and nothing happens you are set! Otherwise we may have
an install problem and you should come find me in office hours. 
