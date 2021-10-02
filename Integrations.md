## BetonQuest integration

### Events you can use in BetonQuests:

_notquests_triggerobjective triggername_

_notquests_action actionname questname_(optional - only used for {QUEST} placeholder in the action)

_notquests_startquest questname_   (optional: -force -silent -notriggers)

_notquests_failquest questname_

_notquests_abortquest questname_ //Just removes the quest from the player if it's active. Does not fail the quest

_notquests_questpoints action(set/add/remove) amount_   (optional: -silent)


### Conditions you can use in BetonQuests:
_notquests_requirement requirementtype string int_

_notquests_is_quest_active questname_

_notquests_active_quest_is_objective_unlocked questname objectiveid_

_notquests_active_quest_is_objective_completed questname objectiveid_