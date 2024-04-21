# Guidelines
#TODO: guidelines for the actual content of patrols

# Formatting
#TODO: transfer info from patrol [redux doc](https://docs.google.com/document/d/1Vuyclyd40mjG7PFXtl0852DlkcxIiyi_uIWxyi41sbI/edit)

## Patrol Template
This is a good starting point for writing your own patrols. 

```py
{
	"patrol_id": "some_unique_id",
	"biome": [],
	"season": [],
	"types": [],
	"tags": [],
	"patrol_art": null,
	"patrol_art_clean": null,
	"min_cats": 1,
	"max_cats": 6,
	"min_max_status": {
		"apprentice": [0, 6],
		"medicine cat apprentice": [0, 6],
		"medicine cat": [0, 6],
		"deputy": [0, 6],
		"warrior": [0, 6],
		"leader": [0, 6],
		"healer cats": [0, 6],
		"normal adult": [0, 6],
		"all apprentices": [0, 6]
	},
	"weight": 20,
	"chance_of_success": 50,
	"relationship_constraint": [],
	"pl_skill_constraint": [],
	"intro_text": "The patrol heads out.",
	"decline_text": "And they head right back!",
	"success_outcomes": [
		{
			SEE OUTCOME BLOCK TEMPLATE
},
{
			SEE OUTCOME BLOCK TEMPLATE
		},
	],
	"fail_outcomes": [
		{
			SEE OUTCOME BLOCK TEMPLATE
},
{
			SEE OUTCOME BLOCK TEMPLATE
		},
	],

	"antag_success_outcomes": [
		{
			SEE OUTCOME BLOCK TEMPLATE
},
{
			SEE OUTCOME BLOCK TEMPLATE
		},
	],

	"antag_fail_outcomes": [
		{
			SEE OUTCOME BLOCK TEMPLATE
},
{
			SEE OUTCOME BLOCK TEMPLATE
		},
	],

}
```

## By Parameter - Patrol
What each parameter does, and what the options are for patrol.

**patrol_id:str**
>patrol_id is a unique string used to identify the patrol. It does not affect patrol behavior, but it allows us to easily find patrols.

**biome: list[str]**
>This controls the biome the patrol appears in. 

| string        | use                              |
|---------------|----------------------------------|
| "mountainous" | appears in the mountainous biome |
| "plains"      | appears in the plains biome      |
| "forest"      | appears in the forest biome      |
| "beach"       | appears in the beach biome       |
| "any"         | appears in any biome             |

**types: list[str]**
>Tags are used for some filtering purposes, and some odd-and-ends. Tags never affect outcome. 

| tag            | use                                                                                                                                                                                                                                                                                                                   |
|----------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "romance"      | Marks the patrol as a romance patrol. Romance patrols are special, and are filtered to require patrol leader (p_l) and random cat (r_c) to to be potential mates or current mates. If any outcomes have effects on romantic-like, make sure this tag has been added, and the romantic-like is applied to p_l and r_c. |
| "rom_two_apps" | Does nothing on its own. When "romance" present, check for potential mate or current mate between app1 and app2, rather than p_l and r_c                                                                                                                                                                              |
| "disaster"     | These patrols are only possible when mass extinction is turned ON. Used to mark patrols where the entire patrol can die or become lost.                                                                                                                                                                               |
| "new_cat"      | Used to mark when a new cat can join during this patrol. Marking these patrols allows for better balancing.                                                                                                                                                                                                           |
| "halloween"    | Used to mark patrols that should only occur around halloween                                                                                                                                                                                                                                                          |
| "april_fools"  | Used to mark patrols that should only occur on april fools                                                                                                                                                                                                                                                            |
| "new_years"    | Used to mark patrols that should only occur on new years.                                                                                                                                                                                                                                                             |

**patrol_art: str**
>The name of displayed patrol art file, without any file extension.

**patrol_art_clean: str**
>If patrol_art contains gore, this line can hold a clean version. The existence of a non-empty string in this parameter marks the patrol art in "patrol_art" as explicit.

**min_cats: int**
>Minimum total number of cats for this patrol.

**max_cats: int**
>Maximum total number of cats for this patrol.

**min_max_status: Dict[str, List[int]]**
>Optional. Allows specification of the minimum and maximum number of specific types of cats that are allowed on the patrol. The format for each dictionary entry is 
>
>"status_type" [min_value, max_value]
>
>To specify that a type of cat can't be on the patrol, use [-1, -1]

| status types              |                                                                     |
|---------------------------|---------------------------------------------------------------------|
| "medicine cat"            | Total medicine cats (not including apprentices)                     |
| "warrior"                 | Total number of warriors (not including leader or deputy)           |
| "leader"                  | Total number of leaders                                             |
| "deputy"                  | Total number of deputies                                            |
| "apprentice"              | Total number of warrior apprentices                                 |
| "medicine cat apprentice" | Total number of medicine cat apprentices                            |
| "healer cats"             | Total number of medicine cats and medicine cat apprentices combined |
| "normal adult"            | Total number of warriors, leaders and deputies                      |
| "all apprentices"         | Total number of warrior apprentices and medicine cat apprentices.   |

**weight: int**
>Controls how common a patrol is. A "normal" patrol would be ~20. A lower number makes the patrol less common, and a higher number make the patrol more common

**chance of success: int**
>Control the chance for a patrol to succeed. Not an exact chance, since there are a lot of other factors (exp, skills) that affect the chance. Still, a higher number here indicates a higher chance to succeed. 

**relationship_constraint: List[str]**
>Optional. Only allows the patrol if the cats meet relationship constraints

| relationship          |                                                                                                                                   |
|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| "siblings"            | All cats on the patrol must be siblings                                                                                           |
| "mates"               | All cats on the patrol must be mates with each-other                                                                              |
| "mates_with_pl"       | All cats on the patrol must be mates with p_l, but don't necessarily have to be mates with each-other.                            |
| "parent/child"        | p_l must be the parent of r_c                                                                                                     |
| "child/parent"        | r_c must be the parent of p_l                                                                                                     |
| "romantic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} romantic-like to all other patrol members. |
| "platonic_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} platonic-like to all other patrol members. |
| "dislike_{value}"     | Value is an integer between 0 and 100. Every patrol member must have more than {value} dislike to all other patrol members.       |
| "comfortable_{value}" | Value is an integer between 0 and 100. Every patrol member must have more than {value} comfort to all other patrol members.       |
| "jealousy_{value}"    | Value is an integer between 0 and 100. Every patrol member must have more than {value} jealousy to all other patrol members.      |
| "trust_{value}"       | Value is an integer between 0 and 100. Every patrol member must have more than {value} trust to all other patrol members.         |

**pl_skill_constraint: List[str]**
>Optional. Only allow this patrol if the patrol leader (p_l) meets at least one of these skill requirements. See elsewhere for skill formatting. 

**intro_text: str**
>The text that displays when the patrol first starts.

**decline_text: str**
>The text that displays if the patrol is declined (do not proceed)

## Outcome Block Template
This is a good starting point for writing your own outcomes.

```py
{
	"text": "The raw displayed outcome text.",
	"exp": 0,
"weight": 20,
"stat_skill": [],
"stat_trait": [],
"can_have_stat": [],
"lost_cats": [],
	"dead_cats": [],
	"outsider_rep": null,
	"other_clan_rep": null,
	"injury": [
{
			"cats": [],
			"injuries": [],
			"scars": [],
			"no_results": false
},
{
			"cats": [],
			"injuries": [],
			"scars": [],
			"no_results": false
}
],
	"history_text": {
		"reg_death": "m_c died while on a patrol.",
		"lead_death": "died on patrol",
		"scars": "m_c was scarred on patrol",
	}
	"relationships": [
{
			"cats_to": [],
			"cats_from": [],
			"mutual": false,
			"values": [],
			"amount": 5
},	
{
			"cats_to": [],
			"cats_from": [],
			"mutual": false,
			"values": [],
			"amount": 5
		}
],
"new_cat" [
	[],
	[]
],
"art": "patrol_outcome_art",
"art_clean": "non_gore_outcome_art"
}
```

## By-Parameter - Outcome
What each parameter does, and what the options are for outcomes.

**text: str**
>The displayed text. Unlike intro text, can include stat cat (s_c) and new cat (n_c:{index}) names.

**exp: int**
>The amount of exp cats receive (sorta). The exact amount also depends on the number of cats and current EXP levels, but in general, a higher number here means more exp. If exp is 0, no exp will be given. 

**stat_skill: List[str]**
>Optional. Including this "stat_skill" or "stat_trait" makes this a stat outcome, which can only occur if a stat cat can be found. Requires stat cats to have at least one of these skills. For s_c to be used anywhere in the outcome, "stat_skill" or "stat_trait" must be included. See elsewhere for skill formatting. 

**stat_trait: List[str]**
>Optional. Including this "stat_skill" or "stat_trait" makes this a stat outcome, which can only occur if a stat cat can be found. Requires stat cats to have one of these traits. For s_c to be used anywhere in the outcome, "stat_skill" or "stat_trait" must be included.

**can_have_stat: List[str]**
>Optional, although strongly encouraged for all outcomes (it helps with readability and catching errors). Overrides default behavior or adds additional requirements for stat_cat picking. 
>
>Default behavior: 
>In 1 and 2 cat patrols, only p_l can be stat_cat.
>In 3+ cat patrols, p_l and r_c can't be stat_cat, but anyone else is eligible. 

To override default behavior:
| string         | new behavior                                                                                                                                                                                                                                                 |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| "p_l"       | Patrol leader (p_l) can be stat cat                                                                                                                                                                                                                          |
| "r_c"       | Random cat can be stat cat                                                                                                                                                                                                                                   |
| "app1"      | app1 (the first apprentice) can be stat cat                                                                                                                                                                                                                  |
| "app2"      | app2 (the second apprentice) can be stat cat                                                                                                                                                                                                                 |
| "not_pl_rc" | Any cat but p_l or r_c can be stat_cat. This is the default behavior for 3 + cat patrols. This allows that requirement to be applied to 2 and 1 cat patrols. Note that, with this constraint, no cats will be allowed to be stat_cat on 1 and 2 cat patrols. |
| "any"       | Any cat can be stat_cat. Still subject to the additional requirement tags below, if present. Be careful with using s_c's name when this is used - it might lead to self-interaction                                                                          |

To add additional requirements to stat_cat:
| string      | additional requirement                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| "adult"  | Stat cat can't be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                            |
| "app"    | Stat cat must be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                             |
| "healer" | Stat cat must be a medicine cat or medicine cat apprentice. Note that this doesn't override default behavior, only adds an additional requirement. |

**lost_cats: List[str]**
>Optional. Indicates which cats will become lost. 

| tag      | additional requirement                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| "adult"  | Stat cat can't be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                            |
| "app"    | Stat cat must be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                             |
| "healer" | Stat cat must be a medicine cat or medicine cat apprentice. Note that this doesn't override default behavior, only adds an additional requirement. |

**dead_cats: List[str]**
>Optional. Indicates which cats will die.

| tag      | additional requirement                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| "adult"  | Stat cat can't be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                            |
| "app"    | Stat cat must be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                             |
| "healer" | Stat cat must be a medicine cat or medicine cat apprentice. Note that this doesn't override default behavior, only adds an additional requirement. |

**injury: List[Dict[str, various]]**
>Optional. Indicates which cats get injured, and how. In classic mode, there are no conditions, so you can include a "scars" line to scar the cat instead. You can include as many of the following blocks (in a list) as you want. 
>
>```py
>{
>	 "cats": [],
>	 "injuries": [],
>	 "scars": []
>	 "no_results": false
>}
>```
>
>Parameter for each:
>
>**cats: List[str]:** Which cats are injured

| tag      | additional requirement                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| "adult"  | Stat cat can't be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                            |
| "app"    | Stat cat must be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                             |
| "healer" | Stat cat must be a medicine cat or medicine cat apprentice. Note that this doesn't override default behavior, only adds an additional requirement. |

>**injuries: List[str]:** Pool of injures to draw from

| tag      | additional requirement                                                                                                                             |
|----------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| "adult"  | Stat cat can't be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                            |
| "app"    | Stat cat must be an apprentice. Note that this doesn't override default behavior, only adds an additional requirement.                             |
| "healer" | Stat cat must be a medicine cat or medicine cat apprentice. Note that this doesn't override default behavior, only adds an additional requirement. |

>**scars: List[str]:** Optional. If in classic mode, give this scar. 

#TODO: unfinished
