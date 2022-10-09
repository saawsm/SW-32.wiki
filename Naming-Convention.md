The naming convention that this project uses for naming PCBs. Source code uses this naming convention when referring to a specific module or board.

### Main PCB / Completed Device (2 digits)
   
`SW<model_number><number_channels * 2>`
      
### Modules / Panels (3 character)
   
`SW<model_number><type><variant>`

*2-digit codes define the <u>max</u> channel count for a given model_number when dealing with 3 character codes.*

### Legend

`model_number`: A unique number indicating the overall design. Boards "should" be compatible if `model_number` is the same.

`type`: Defines the type of module by using a mnemonic character.
- F. Front Panel
- X. Driver Module
- E. Expansion Module
- O. Output Module
- C. Front Panel Cover

`variant`: The variant of this type. Starts at 1. (Not a revision number)
