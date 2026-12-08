# static:count shapes (2026-12-05)
Emitted at libcockatrice_rules/libcockatrice/rules/effects/effect_static.cpp:95 (EffectStaticSpec::parse), NOT by any Count$ expression.
It fires when an Effect link has an empty StaticAbilities$ (and no Triggers$) or more than one name (comma/space).
Cardsfolder scan of "Effect" links:
- ~418 have neither StaticAbilities$ nor Triggers$: 343 ReplacementEffects$ only, 16 +IsCurse, 12 +ImprintCards, 6 +Stackable, 5 +SetChosenNumber, 6 no params (SubAbility-only), rest misc.
- ~60 name several statics. Mode combos: Continuous+Continuous 15, Continuous+RaiseCost 6, Continuous+ReduceCost 4, CantBeActivated+CantBeCast 2, MustAttack+MustBlock 2, Continuous+MustBlock 2, CantGainLife+CantPreventDamage 2, CantAttack+CantBeCast 2, CantAttack+MustAttack 2, MustAttack+MustAttack 2, 3-8 name combos ~10, singletons ~15.
No SVar Count$ P/T form is refused under this reason. Count$ in static P/T is handled by PtStatic/count_expr already.
