# targets:many shapes (TGT-MANY, 2026-12-05)

Emitted by script_support.cpp checkParams (TargetMax/TargetMin other than 0/1) and checkChain (a second link with ValidTgts), plus animate/copy/gain_control/set_state specs.
Grouping from a scan of all cardsfolder chains (distinct scripts per shape; one script can be in several):

Same link, several arrows (arrows are read per spell, one set):
- Pump TargetMax N: 66   -> now automated (loops every target)
- Tap TargetMax N: 58, Untap 25 -> automated
- PutCounter / RemoveCounter TargetMax N: 42 (+7 MoveCounter) -> PutCounter/RemoveCounter automated; MoveCounter manual
- ChangeZone/Destroy/DealDamage with TargetMax$ X / Count$ / OneEach / MaxTgts: ~63+19+11+12+10+9 -> automated when the amount reads through CountExpr (not the target) at resolve; else manual
- TargetsWithSameController 26, TargetsWithDifferentControllers 3, TargetUnique 13 -> checked on resolve (same/different); TargetUnique trivially holds in one link
- Animate 13, GainControl 9+, Effect 9, ExchangeControl 8, CopyPermanent 6, MoveCounter 7, RepeatEach 6, Phases 4: manual (reason targets:many)

Two or more targeted links (arrows carry no link, so no way to say which arrow answers which link):
- TargetOnly+DealDamage 46, ChangeZone+ChangeZone 29, TargetOnly+Fight 23, DealDamage+DealDamage 20, Pump+Fight 18, Pump+Pump 15, Pump+DealDamage 14, PutCounter+Fight 13, TargetOnly+TargetOnly 11, others <10 each
-> stay manual, reason now `targets:links` (was targets:many)

Not done: dropping illegal targets at resolve (illegal arrow still refuses the whole resolve), zero arrows for "up to" spells (refused with the hand-resolve hint).
