### Meeting Notes

###### Date: July 14
- Meet with Dan decided to be held every monday at 2pm GMT
- Explore cicero-core to find areas that are causing trouble with webpack bundling
- Leverage code of template-studio into VSCode extension
- Think about implementing an ``Open in VSCode`` feature into template studio as an optional goal
- Research is required on the LSP part to better understand trade-offs



### Updates
###### Date: July 14
- Done with setting up project structure and basic webpack config to get started with.
- Created a seperate webCommandHandlers module for the time being.
- Started working on fixing ``fs.readFileSync() not found`` error in showPreview command. Problem was detected with ``glob`` module which requires some research/digging-up before refactoring and should not be a major issue.




### Current Status
- ShowPreview works in non-template directories where ``glob`` is not used to load stand alone model file.
