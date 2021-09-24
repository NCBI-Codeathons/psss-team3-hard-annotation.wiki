Probably everyone on this project has at least passing familiarity with using git and github. Just in case that's not true: this is a good
(really simple) tutorial:
[https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners](https://product.hubspot.com/blog/git-and-github-tutorial-for-beginners)


General conventions, loosely based on [GitHubFlow](https://guides.github.com/introduction/flow/):

* Please do not edit the main branch directly. 
    * Create a branch, with a descriptive name, off of main (or off of another branch, if appropriate)
    * When you'd like to merge your content back into the main branch, please use a pull request, and let someone else accept it (i.e. don't merge/push directly to main)
* Push your commits (within their branch) to github regularly. At least at the end of every day; probably a lot more often. 
    * Don't commit executables, large files.
* Commit early, commit often. Each time you have some change that you think should be captured as an atomic element, commit it. This makes it easier for you to effectively keep track of what you've done, and (for example) figure out when bugs may have cropped up in your work. 
This is the= "micro-commit" strategy - let's follow it. See these [[two](https://crealytics.com/blog/5-reasons-keeping-git-commits-small/)]        [[links](https://lucasr.org/2011/01/29/micro-commits/)] for motivation.
* (more here?)
