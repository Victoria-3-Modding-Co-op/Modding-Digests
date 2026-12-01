# Release 1.15.3
Country formation has gotten a documentation file and seems to have been changed.
## State Traits - Technology Modifiers
State traits now support conditional modifiers for technologies.
```
state_trait_scottish_highlands = {
	icon = "gfx/interface/icons/state_trait_icons/mountain.dds"

	modifier = {
		state_infrastructure_mult = -0.1
		state_construction_mult = -0.1
		building_group_bg_agriculture_throughput_add = -0.1
		building_group_bg_ranching_throughput_add = 0.1
	}

	technology_modifier = {
		technologies = { dynamite }
		modifier = {
			state_construction_mult = 0.05
		}
	}
}
```
## Script Documentation 
 * [Table of Contents](changes_script_docs.md#table-of-contents)
 * [Triggers](changes_script_docs.md#triggers)
 * [Event Targets](changes_script_docs.md#event-targets)
## Relevant Type Documentation Changes
You can find a diff of these files in the repository:
* [common/country_formation](types/country_formation.md)
* [common/interest_tier_types](types/interest_tier_types.md)
* [common/modifier_type_definitions](types/modifier_type_definitions.md)
## Data Type Documentation
* [Table of Contents](changes_data_types.md#table-of-contents)
* [Types](changes_data_types.md#types)
## File Changes
There are file changes.
A detailed list can be found below.

**Link:** [File Changes](changes_files.md)