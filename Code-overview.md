# Code overview

The plan for our autonomous this year is to have one program, that, through the Vuforia code and dip switches, can determine where it is on the field and decide what course of action to take and run the appropriate code.

## Dip switch function

On our robot this year, we will have a set of dip switches to manually configure the autonomous code before each match.
Here is a list of each switch and why we have it.

1. Foundation Mover
   * If we turn on the switch, our autonomous will move the foundation in addition to its normal routine when on the    
    quarry side of the field.

2. Override to park
   * This will override the code and have the robot immediately park on the middle line.

3. Override to move stone
   * This will override the code and have the robot find the skystone, take it over the line and park.