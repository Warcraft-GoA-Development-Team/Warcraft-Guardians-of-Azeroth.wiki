Hello! In this article you will find the code style that we use in events, decisions, traits etc. It is advisable to follow this style so that different developers do not get lost in each other's code.

# Order of Lines
There should be gaps (empty lines) between the numbered groups written below. In essence, all conditions in the same number group will occur together in one code block.

## [Conditions](https://ck2.paradoxwikis.com/Conditions)
1. `has_dlc`, `is_untouchable_trigger`, `can_rule_peacefully_trigger`
2. `ai`, `is_playable`, `is_adult`, `is_incapable`, `prisoner`, `is_inaccessible_trigger`
3. `is_ruler`, `is_landed`, `independent`, `is_tributary`, `mercenary`, `holy_order`, `controls_religion`, `is_offmap_governor`, `government`, `tier`, `war`, `in_revolt`
4. `character`, `is_within_diplo_range`, `same_realm`
5. Flags/traits/modifiers working as cooldowns, attempt limits and other blockers.
6. Being type (`being_` traits) , race (`creature_` traits), class (`class_` traits), mana triggers (`has_5_mana_trigger`, `has_4_mana_trigger` etc.), religion, culture, other traits.
7. Wealth, piety, prestige, society currency, offmap currency and user variables.
8. Other conditions