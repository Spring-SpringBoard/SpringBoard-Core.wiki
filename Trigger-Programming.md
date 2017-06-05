Scenario programming consists of writing triggers - components that consist of events, conditions and actions.
Each trigger can have multiple events - *any* of which can invoke it. Once the trigger has been invoked, *every* condition will be checked, and only if *all* of them are true, *all* actions will be executed.

Take an example trigger: "If the health points of the unit that entered area 2 is smaller than 50%, destroy that unit". This can be written as follows::
    
    Events: - Unit enters area
    Conditions: - Entered area == area2
                - hp%(trigger_unit) < 50
    Actions: - Destroy_unit(trigger_unit)

To do just that using the in-game editor, do the following:

1. Open the triggers window and add a new trigger.

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/new_trigger.jpg">
</p>

2. Add a new event and chose "Unit enters area" from the combobox.

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/new_event.jpg">
</p>

3. Add a new condition and choose Compare area. Select trigger area as first, and choose area2 by clicking on the "Predefined area" button and selecting it on the map.

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/compare_area.jpg">
</p>

4. Add another condition where you will compare numbers. Compare "50", using the relation ">", and select expression as the second number. In the new window, select Unit Health% of "Trigger Unit".

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/unit_health_percent.jpg">
</p>

5. Lastly, add a new Destroy unit action.

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/destroy_unit.jpg">
</p>

6. This is how your trigger should look. Confirm it by clicking on the OK button.

<p align="center">
    <img src="http://spring-springboard.github.io/SpringBoard-Core/_images/final_trigger.jpg">
</p>