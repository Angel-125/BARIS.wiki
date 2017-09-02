Event cards offer a bonus or challenge to players depending upon what the card's effects are. BARIS has several cards already, but you can create your own very easily by following the standard format. Below is a sample event, found in 000BARIS/EventCards/EventCards.cfg: 

```
EVENTCARD
{
    name = Open House
    imageFilePath = WildBlueIndustries/000BARIS/EventCards/OpenHouse
    description = After public interest in the space program decreased, the Administration held an open house to showcase current projects. Crowds of people flocked to KSC for tours and raised public awareness, but a few things got damaged.
    EVENTRESULT
    {
        type = currencyChange
        currency = reputation
        multiplier = 5 //5% increase
    }
    EVENTRESULT
    {
        type = currencyChange
        currency = funds
        multiplier = -5 //5% decrease
    }
}
```

# EVENTCARD Fields
**EVENTCARD**: This is the name of the Event Card node. Any config file with one or more EVENTCARD nodes will be read by BARIS.

**name**: This required field is the name of the card. It is the title displayed to users.

description: This required field provides the flavor text for the user.

**imageFilePath**: This optional field supplies a path to an image for the card to display. The image should be 256 pixels by 256 pixels. If not provided, the BARIS icon is used instead.

**EVENTRESULT**: Each card must have at least one EVENTRESULT node. For details, see below.

# EVENTRESULT Fields

**type**: This required field specifies the type of event result. It can be one of: currencyChange, astronautStatusChange, astronautRecruited, vehicleIntegrationLost, vehicleIntegrationPaused, vehicleIntegrationCompleted, workerPayIncrease, qualityCheck.

The other parameters in the EVENTRESULT node will depend upon the specific result type. See below for details.

## currencyChange

**currency**: The type of currency to change. it can be one of: funds, reputation, or science.

**multiplier**: This optional field specifies what percentage to multiply the currency by. So a value of 5 will increase the currency by 5% while a -5 decreases the currency by 5%.

**modifier**: This optional value specifies how much to increase or decrease the currency by. If multiplier is present, it will take precedence.

## astronautStatusChange

**status**: This required field specifies what status change to apply. It can be one of: dead, missing, or badS.

## astronautRecruited

**rank**: This optional value specifies what rank to recruit the new astronaut at. Its value can range between 0 and 3.

**isBadass**: This optional value specifies whether or not the astronaut is a badass.

## vehicleIntegrationLost

**isVAB**: This required value specifies whether or not the vehicle integration effort that's lost is in the VAB (if set to true) or SPH (if set to false).

## vehicleIntegrationPaused

**minDays**: This value specifies the minimum number of days that all vehicle integration efforts will pause. If vehicle integration is already paused, then this number will be added to the work stoppage.

**maxDays**: This optional value specifies the maximum number of days that all vehicle integration efforts will pause. If included, then BARIS will select a random number of days between minDays and maxDays.

## vehicleIntegrationCompleted

There are no parameters for this event result type.

## workerPayIncrease

workerType: This optional field specifies which type of worker whose pay will increase. It can be one of: astronaut or construction. If omitted, then the pay for both astronauts and workers will be affected.

**multiplier**: This optional field specifies what percentage to multiply the pay increase/decrease by. So a value of 5 will increase the currency by 5% while a -5 decreases the currency by 5%.

**modifier**: This optional value specifies how much to increase or decrease the pay by. If multiplier is present, it will take precedence.

## qualityCheck

**modifier**: This optional value specifies how much to modify the next quality check or reliability check by. Positive values improve the roll, while negative values worsen it.

**isSuccess**: This optional value specifies that the next quality or reliability check is an automatic success (if set to true) or automatic failure (if set to false). Be sure to omit if you don't want an automatic success/fail.

**isCriticalFail**: This optional value specifies that the next quality or reliability check is an automatic critical success (if set to true) or automatic failure (if set to false). Be sure to omit if you don't want an automatic critical success/fail.


**performImmediately**: This optional value specifies that the quality or reliability check should be performed immediately instead of being scheduled for the next quality/reliability check.