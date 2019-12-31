## Roadmap 

There are a number of things that need to be developed and improved upon from the previous experiment.
They will be subdivided into the following categories:

- Back End *(Important behind the scenes stuff that you don't necessarily see)*
- Front End *(User interface, making sure this thing is not only pretty but intuitive and user friendly)*
- User Functionality *(The meat and potatoes. Pulling files from different cases with different roles etc)*
- Lessons Learned *(Issues that have been outstanding or have bothered me about the previous version that I'd like to fix)*

### Back End (_100%_)

- **Google Analytics API** (_100%_)
    - Implement the same functionality that exists in the current version (*though cleaned up*) so that I can track usage and build a case for this to be implemented into CPIN
- **GutHub Issues API Integration** (_100%_)
    - For automatic issue creation
    - This is so if the program crashes or runs into an issue I can have the program automatically add an issue to the project so that I know about it immediately and can get the details on what occurred
- **Concurrent Case Downloading** (_100%_)
    - It sure would be nice to throw a bunch of case #s into this and it just automatically do them all (*even potentially at the same time!*)
- **Program Log** (_100%_)
    - Have a detailed output of what the program did at every step so if any issues pop up we can reference the log to see what happened
- Automatic Updating
    - This way everyone can update when ready and I don't need to chase after people anymore!

### Front End (_75%_)

- Develop an interface that supports multiple items in CPIN that can hold attachments (*participant, case, provider*) without feeling clunky (_50%_)
- Add tool bar items that can bring up this wiki, check for updates, see logs, and report bugs from inside the program (_100%_)
- Include more appropriate icons and feedback to notify a user of any issues or the current status of the program (_75%_)

### User Functionality (_51%_)

- Download attachments within specific date range (between 2 dates, before/ after date) (_0%_)
- Ability to exclude/include attachments based on Document type. (_0%_)
- Implement case types for different roles so users with different levels of access can use this program
    - **Protection Worker Access** (_85%_)
        - Person Record (_0%_)
        - Provider Record (_0%_)
        - Historical Case Record (_100%_)
        - Screening Case (_100%_)
        - Investigation Case (_100%_)
        - Ongoing Case (_100%_)
        - Child In Care Case (_100%_)
        - Adoption Case (_100%_)
        - Kinship Service Case (_100%_)
        - Voluntary Youth Service Agreement Case (_100%_)
        - Continued Care & Support for Youth Case (_100%_)
        - Renewed Youth Supports Case (_100%_)
        - Other Child Welfare Case (_100%_)
    - **Supervisor Access** (_85%_)
        - Person Record (_0%_)
        - Provider Record (_0%_)
        - Historical Case Record (_100%_)
        - Screening Case (_100%_)
        - Investigation Case (_100%_)
        - Ongoing Case (_100%_)
        - Child In Care Case (_100%_)
        - Adoption Case (_100%_)
        - Kinship Service Case (_100%_)
        - Voluntary Youth Service Agreement Case (_100%_)
        - Continued Care & Support for Youth Case (_100%_)
        - Renewed Youth Supports Case (_100%_)
        - Other Child Welfare Case (_100%_)
    - **Local Administrator Access** (_85%_)
        - Person Record (_0%_)
        - Provider Record (_0%_)
        - Historical Case Record (_100%_)
        - Screening Case (_100%_)
        - Investigation Case (_100%_)
        - Ongoing Case (_100%_)
        - Child In Care Case (_100%_)
        - Adoption Case (_100%_)
        - Kinship Service Case (_100%_)
        - Voluntary Youth Service Agreement Case (_100%_)
        - Continued Care & Support for Youth Case (_100%_)
        - Renewed Youth Supports Case (_100%_)
        - Other Child Welfare Case (_100%_)

### Lessons Learned (_20%_)
     
- Handle situation where there are no items to combine into a pdf. Apparently the program just crashes! (_0%_)
- Prompt for password on every use (_100%_)
    - While I'm sure people enjoyed the simple run and go, for security reasons this really should be something that you input every time
- Exclude attachments from other agencies (_0%_)
    - Not sure if this is actually possible but I want to check that out
- Exclude any attachments that have been marked privileged  (_0%_)
- Handle scenario where attachments have super long names (_0%_)
    - Apparently there are some attachments in the system that have a name so long that Windows throws an error at me when trying to save it somewhere