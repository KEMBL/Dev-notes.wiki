A set of useful tools which are able to help in a developing process

# Contents

* [Software](#software)
* [Git tools](#git-tools)

## Software

We will need these applications, install them:

* [Visual studio code](https://code.visualstudio.com) (VS Code)
* [NodeJs](https://nodejs.org/en/)
* [Sourcetree](https://www.sourcetreeapp.com) for GIT works
* [Google chrome](https://www.google.com/chrome/) - it has a good integration with Vs Code

## Git tools

### PlastiSCM Merge tool [Windows]

Very nice tool to solve GIT conflicts supports all new methods and can do some things auto

Download: https://www.plasticscm.com/download/

More info: https://www.plasticscm.com/features/semantic-version-control.html

### How to set up cool merge tool from PlastiSCM for Sourcetree
        
        1) Download and install only client tools from links above

        2) In SourceTree go to menu
        Tools / Options / Diff
        External Diff Tool: Custom
        Command: c:\Program Files\PlasticSCM5\client\mergetool.exe
        Arguments: -s="$LOCAL" -d="$REMOTE" -a

        Merge
        Merge Tool: Custom
        
        Diff Command: c:\Program Files\PlasticSCM5\client\mergetool.exe
        Arguments: -s="$LOCAL" -d="$REMOTE" -a

        Merge tool:
        Diff command: c:\Program Files\PlasticSCM5\client\mergetool.exe
        Arguments: -b="$BASE" -s="$LOCAL" -d="$REMOTE" -a -r="$MERGED"

