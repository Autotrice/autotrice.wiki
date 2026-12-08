# Coverage blockers: top 25 refusal reasons by card face

Previous (commander-rules 83e1c01cf) vs now (887577e61), faces:
- Fully automated: 11781 (33.2%) -> 13256 (37.4%)
- Partly automated: 2997 (8.4%) -> 3173 (8.9%)
- Manual: 20693 (58.3%) -> 19042 (53.7%)

Generated 2026-12-05 from commander-rules 887577e61. Format: count (previous count where the reason was in the previous top 25), reason.

1356  targets:none  (was 1949)
525  static:mode.Continuous
384  expr:DealDamage.NumDmg  (was 467)
378  api:TargetOnly  (was 376)
344  param:ChangeZone.ChangeType  (was 343)
337  static-param:Continuous.AddAbility  (was 337)
315  trigger-param:Phase.CheckSVar  (was 315)
314  static:count  (was 396)
313  static-param:Continuous.Condition  (was 313)
309  prompt:after-draw  (was 309)
289  static-param:Continuous.AddType  (was 289)
279  trigger-param:Phase.IsPresent
276  api:RepeatEach  (was 276)
275  param:Pump.Duration  (was 272)
274  api:ChooseCard  (was 272)
273  api:Play  (was 272)
270  param:ChangeZone.Hidden
268  api:ImmediateTrigger
268  targets:many  (was 1023)
267  valid:Player
252  param:Discard.Mode
251  static-param:Continuous.AddTrigger
237  static-param:Continuous.EffectZone
227  param:ChangeZone.DefinedPlayer
220  expr:Token.TokenAmount  (was 293)
