# Script Documentation 1.15.3
## Table of Contents
 * [Triggers](#triggers)
 * [Event Targets](#event-targets)
## Notes
 * **Changed** means the description, scopes or anything related to the documentation for this element has changed

## Triggers
| Type | Trigger | Trait | Value Type | Description |
|--|--|--|--|--|
| Added | `trade_capacity_delta` | Value |  -  | Compares the unused trade capacity of a given state   |
| Changed | `has_or_is_contesting_state_in_state_region` | Type Key | map_data/state_regions | Check if country has a state in the state region, or opposes a country that holds one in a war or diplomatic play - i.e. the region has not been settled away from it   |
| Changed | `owns_entire_or_is_contesting_state_region` | Type Key | map_data/state_regions | Check if country owns the entire region, or opposes a country that holds a state in it in a war or diplomatic play - i.e. the region has not been settled away from it   |

## Event Targets
| Type | Event Target | Description |
|--|--|--|
| Added | `ai_become_subject_value` | Scope to AI desire of target country to become a subject of scope country (example: value = ai_become_subject_value:root) |