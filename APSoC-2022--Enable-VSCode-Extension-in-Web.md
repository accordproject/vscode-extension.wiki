### Meeting Notes

###### Date: July 14
- Meet with Dan decided to be held every monday at 2pm GMT
- Explore cicero-core to find areas that are causing trouble with webpack bundling
- Leverage code of template-studio into VSCode extension
- Think about implementing an ``Open in VSCode`` feature into template studio as an optional goal
- Research is required on the LSP part to better understand trade-offs

###### Date: July 18
- Demo of showPreview was shown.
- Refactoring file writing of modelsManager was discussed.

###### Date: July 25
- Dan suggested reusing the desktop extension's code as much as possible.
- Discussed css modification that can be done to grammar template preview.
- First PR to be possibly merged in the next week or so.
- Code is to be cleaned up and features are to be tested in ``both`` web and desktop.


### Updates
###### Date: July 15
- Done with setting up project structure and basic webpack config to get started with.
- Created a seperate webCommandHandlers module for the time being.
- Started working on fixing ``fs.readFileSync() not found`` error in showPreview command. Problem was detected with ``glob`` module which requires some research/digging-up before refactoring and should not be a major issue.

###### Date: July 17
- Replaced ``glob.Sync`` with ``vscode.workspace.findFiles``. Related docs can be found [here](https://code.visualstudio.com/api/references/vscode-api#RelativePattern)
- Tested showPreview in web mode. Works fine.
- Next step: Refactor writing logic to file system in ``downloadModels`` command.

###### Date: July 19
- PR with webpack setup and showPreview function was made [here](https://github.com/accordproject/cicero-vscode-extension/pull/128).


###### Date: July 24
- Wrote a custom ``filewriter`` to enable file writing in web.
- Enabled ``Download External Models`` and ``Export Class Diagram`` for a concerto file.

###### Date: July 29
- ``Export Cicero Archive`` and ``Parse Clause`` has been enabled.
- Referred to template studio to compile ``cicero-core`` for web.

###### Date: Aug 1
- Dan mentioned a possible refactor in cicero ``loadTemplate`` logic.
- Comments were made on the previous PR.
- The PR requires more work with comments at various positions etc.


###### Date: Aug 3
- Prepared slides and a demo video for ApSoC mid evaluation


### Current Status
- ShowPreview works in non-template directories where ``glob`` is not used to load stand-alone model files.
- ``Download External Models`` and ``Export Class Diagram`` has been enabled. [Here](https://drive.google.com/file/d/1Ml7jcCBNizOhEd039YURmdfQhHFAoGJF/view?usp=sharing) is a demo.
- ``Export Cicero Archive`` and ``Parse Clause`` has been enabled. [Here](https://drive.google.com/file/d/1suwdGFIrf0pOY7nSGhqzug6FPy7VazQd/view?usp=sharing) is a demo.
- Mid evaluation slides can be found here ``https://docs.google.com/presentation/d/1RW-sXhPNwwTPzahvDowwKr8fjfeTSi0mD6hd6JUzt34/edit?usp=sharing``



