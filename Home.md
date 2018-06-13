# org-brain-layer
Welcome to the wiki for the Spacemacs layer for [org-brain](https://github.com/kungsgeten/org-brain)

## Install

**Note:**

Make sure you have a working [Spacemacs](https://github.com/syl20bnr/spacemacs) installation.

To install this layer, first clone the repository

```bash
git clone https://github.com/anirudh-c/org-brain-layer ~/.emacs.d/private/org-brain
```

Now add ```org-brain``` to your ```dotspacemacs-configuration-layers```

Compile your dotfiles with ```SPC f e R``` or ```M-m f e R```

## Usage

The main function to be used is ```org-brain-visualize``` which is bound to ```C-;```. So press ```C-;``` and you will be prompted for an entry.
For the sake of this tutorial make an entry by the name of index. 

If you see the folder ```~/brain```, there is a simple orgfile by the name of index created.

Now let's add some children to our index

```,``` is the leader key. So press ```,c``` to add a child. This creates a child for index with a file in the ```~/brain``` directory. 

```bash
$ ls ~/brain
index.org child.org
```

You can delete a child by using
```,C```. Again you will have to type out the child name (don't worry, helm will complete it for you).

You can also create heading entries which are children which are not associated with a file using ```,h```.

You can open a child's file using ```,o``` or edit any entry in your brain by using ```,O``` and typing out the 
name of the entry.

You can further experiment with the keybindings and learn more from the [README](https://github.com/kungsgeten/org-brain/blob/master/README.org) of the package
org-brain
