Defines countries that can be formed. The key is the tag of the country to form; it needs a matching entry in common/country_definitions. That definition's cultures are the formation's cultures.

Fields
- states: List of state region keys that make up the formation. Use only one of states, geographic_region and use_culture_states.
- geographic_region: Geographic region key; its state regions make up the formation.
- use_culture_states: <yes/no> If yes, the formation is made up of the homeland states of its cultures. Default no.
- required_states_fraction: Fixed-point. Fraction of the formation's states the forming country must own. Default DEFAULT_STATES_REQUIRED_TO_FORM_COUNTRY (0.75).
- is_major_formation: <yes/no> If yes, the formation is a major unification with formation candidates and unification/leadership plays. Default no.
- unification_play: Diplomatic play type used to unify a major formation.
- leadership_play: Diplomatic play type used to contest leadership of a major formation.
- max_num_formation_candidates: Integer. Maximum number of formation candidates for a major formation. Default DEFAULT_MAX_NUM_COUNTRY_FORMATION_CANDIDATES (3).
- potential: Country trigger. Whether the formation is shown to the country at all.
- possible: Country trigger. Whether the country can form it right now.
- can_be_formation_candidate: Country trigger. Whether the country can be a candidate for a major formation.
- can_be_unification_target: Country trigger. Whether the country can be targeted by the unification play.
- should_target_state_in_unification_play: State trigger. Whether a homeland state is a target of the unification play. Empty means every homeland state.
- inherit_primary_culture: Culture trigger. Evaluated once for each primary culture the forming country had before forming; the culture is kept if it passes. Root is the culture, scope:country is the forming country. Empty means every former primary culture is kept.
- ai_will_do: Country trigger. Whether the AI will form the country.

Primary cultures on formation
The formed country gets the formation's cultures as primary cultures, followed by each of its former primary cultures that passes inherit_primary_culture.

Example
SCA = {
	use_culture_states = yes
	required_states_fraction = 0.75

	inherit_primary_culture = {
		has_discrimination_trait = heritage_nordic
	}

	ai_will_do = { always = yes }
}
