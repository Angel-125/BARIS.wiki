BARIS offers the option to have parts suffer breakdowns and wear out over time, and the option for vehicles to experience launch failures. For these options to work, the mod introduces Quality, Condition, and Mean Time Between Failures (MTBF). The following describes what these terms are and how they’re applied.
## Quality
Quality represents the likelihood that a part will suffer a breakdown and cease functioning. It is a value that ranges between 0 and 100. Not all parts in the game have a quality rating; if they did, the game’s frame rate would drop due to all the calculations involved. Instead, quality is sparingly applied to parts that have a direct impact on game play, such as drills, converters, fuel tanks, and engines.

A part’s quality rating can degrade over time. Once a part exceeds its design life, a failed quality check reduces the part’s quality rating until it reaches 0. Even a successful quality check has a small chance of reducing the part’s quality. And once a part is repaired, it loses a bit of its maximum possible quality, which means the part eventually wears out and ceases to function- unless the Parts Wear Out option is turned off.

A part’s quality may also be restored by performing maintenance on the part, or by repairing a part that no longer functions. The exact specifics depend upon the part, but in general, it takes an astronaut with the RepairSkill (Engineers have it in the stock game) with one level of experience and 1% of the part’s dry mass in Equipment to perform maintenance, and 10% of the part’s dry mass in Equipment to repair a broken part.

The starting quality of a part can vary based upon when it was unlocked in the tech tree, what the level of the VAB/SPH is, how much work was done during vehicle integration, and how many times that type of part has flown. Thus, the first time a Mk1 Command Pod flies, it’s likely to have issues, but if nine pods have flown before, the tenth one is less likely to fail.
### Quality Check
Whether checking a part to see if it has worn out, or checking to see if a vehicle suffers a launch failure, the quality check remains the same. BARIS generates a random number between 1 and 100, applies any event card and facility modifiers, and checks the result against the part’s current quality rating. If the result is a 1, then BARIS declares a critical failure. If the roll succeeds, then no further analysis is needed. If not, the quality check isn’t guaranteed to fail.

Astronauts can avert a failed check if they have the appropriate skill (the required skill depends upon the situation). BARIS applies the astronaut skill bonus- experience counts- as well as any event cards that affect the astronaut bonus. If the roll succeeds, then BARIS declares an astronaut averted result, and notes who saved the day. Otherwise, the quality check declares a failure.

Quality checks are made once per hour of operation as well as each time the part begins operations, if applicable. Quality checks are also made during vessel staging events.
Once completed, it’s up to the various part modules to decide what to do with the quality check results. For instance, ModulequalityControl won’t reduce the current quality rating if a part hasn’t exceeded its design life, but will declare the part broken upon a critical failure even if its design life hasn’t been exceeded.
### Base Quality
Unless otherwise specified, a part type’s base quality starts at 5 points.
### Max Quality
Unless otherwise specified, a part type’s maximum quality is 70. Keep in mind that you can gain additional bonuses from facility upgrades, astronaut skill bonuses, vehicle integration work, and event card modifiers.
### Flight Experience
The more often a type of part flies, the more reliable it becomes. In game terms, for every 10 flights that a part makes, the type gains 1 point of quality. You can rapidly gain flight experience by flying more than one part of the same type on a single flight. Thus, you could fly a single FL-200 fuel tank 10 times to gain a quality point, or 10 tanks on a single flight.
### Facility Bonus
As you upgrade the VAB, SPH, and Astronaut Complex, you gain bonuses to the quality check. At Tier 2, you get a 5-point bonus, and at Tier-3, you get a 10-point bonus. The results aren't cumulative. 
The highest tier of the SPH or VAB is used during the initial quality check. If a check fails, then the Astronaut Complex's upgrade bonus is applied to the astronaut modifier.
### Astronaut Bonus
Experience counts when it comes to averting disaster; astronauts add 2 points per experience rank to the quality check- but only if you have the required skill. In general, most parts require someone with the RepairSkill, but some require the PilotSkill. For the stock game, you can see the available skills by kerbal class in the Traits.cfg file.
### Integration Bonus
When you have Launch Failures enabled, parts don't start with their maximum possible quality rating. Instead, they start at a much lower value, and you have to expend either time, money, or both to improve their quality. This is done by placing a vehicle into a High Bay (VAB) or Hangar Bay (SPH). As you expend time and/or money, the part's quality improves. This is reflected in its Integration Bonus. This bonus only applies to the part that forms a component of a launch vehicle, not all parts of a specific type.
## Condition
Condition represents a part’s current level of quality in relation to its highest possible quality. It represents an overall health of the part, with values consisting of: Excellent, Good, Fair, Poor and Broken. As a part’s current quality drops, so too will its condition. When the condition degrades, the player can perform maintenance on the part to improve it. 

If the condition drops to Broken, then the player can repair the part to restore its current quality to the part’s maximum possible rating, which also restores its condition to Excellent. But be warned. If parts can wear out over time, then its maximum possible quality rating will slowly degrade each time it is repaired.
## Mean Time Between Failures (MTBF)
Mean Time Between Failures is a measurement of, on average, how long a part can function without experiencing a failure. Any part that has a quality rating also has an mtbf rating. In game terms, with one exception, mtbf enables a part to ignore failed quality checks if the part has mtbf remaining. A critical failure will still declare the part broken, however.

MTBF is measured in hours, and degrades by one hour for each hour of operation. Once it reaches zero, the part’s current quality rating will degrade each time it fails a quality check, but even if a quality check succeeds, there’s a slight chance that the current quality will still degrade by a small amount.
When an astronaut performs maintenance, the current mtbf will not be affected; only its current quality rating will. But when an astronaut repairs a broken part, its maximum possible mtbf will drop by 30% if parts can wear out. And like quality, parts created early in the game generally have low mtbf values, but their values can be improved with part upgrades as technology improves.

MTBF does not apply during staging events; a failed check during this stage will cause a part to break regardless of how much MTBF it currently has.
# In Summary
**MTBF** represents how long a part can typically run without suffering failures.

**Quality** represents how likely a part will break, or how likely a stage will fail during a staging event. It is based upon the starting quality and is modified by the part's integration bonus, flight experience for the part type, facility upgrade bonuses, astronaut bonuses, number of times the part has been repaired, and quality cap (if any).

**Condition** provides an overall health of a part and a handy indicator to know when it’s time to maintain the part.