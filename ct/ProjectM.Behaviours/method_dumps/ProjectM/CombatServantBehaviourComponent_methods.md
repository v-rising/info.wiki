Type: CombatServantBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent castOptionsOverride = this.CastOptionsOverride
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(castOptionsOverride, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		endif
        
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(castOptionsOverride, local9) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_182834DEE
        endif
		ulong local11 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		INSN_182834DEE:

		System.Int32 guidHash = castOptionsOverride.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[7]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182834E4A
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182835195
        endif

		INSN_182834E4A:
		local15[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182834E8D
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828351B5
        endif

		INSN_182834E8D:
		local15[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.WalkToDestination()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182834ED0
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_1828351D5
        endif

		INSN_182834ED0:
		local15[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.TeleportToDestination()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182834F13
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1828351F5
        endif

		INSN_182834F13:
		local15[3] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local24) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_182834FD6
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_182835215
        endif

		INSN_182834FD6:
		local24[0] = isInStateInstantAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour2 = this.GenericEnemyBehaviour
		ProjectM.RelocationSettingsAsset relocationSettings = genericEnemyBehaviour2.RelocationSettings
		ulong local29 = 0
		ulong local30 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = ProjectM.BehaviourTreeShared.GenericCombatBehaviour(True, local30, 3, relocationSettings) //(Boolean alertAllies, Boolean wallhack, Single leaveDelay_noAggro, RelocationSettingsAsset relocationSettings)

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_18283503A
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_182835235
        endif

		INSN_18283503A:
		local24[1] = behaviourTreeNodeAuthoring5
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18283508E
        endif

		if (sequenceAuthoring == 0)
            goto INSN_182835255
        endif

		INSN_18283508E:
		local15[4] = sequenceAuthoring
		ulong local34 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_1828350CE
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_182835275
        endif

		INSN_1828350CE:
		local15[5] = behaviourTreeNodeAuthoring6
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour3 = this.GenericEnemyBehaviour
		System.Boolean alertAllies = genericEnemyBehaviour3.AlertAllies
		ProjectM.RelocationSettingsAsset relocationSettings2 = genericEnemyBehaviour3.RelocationSettings

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = ProjectM.BehaviourTreeShared.GenericCombatRelocateBehaviour(relocationSettings2, alertAllies) //(RelocationSettingsAsset relocationSettings, Boolean alertAllies)

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_182835124
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_182835295
        endif

		INSN_182835124:
		local15[6] = behaviourTreeNodeAuthoring7
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring8
		throw new System.NullReferenceException()

		INSN_182835195:

		INSN_1828351B5:

		INSN_1828351D5:

		INSN_1828351F5:

		INSN_182835215:

		INSN_182835235:

		INSN_182835255:

		INSN_182835275:

		INSN_182835295:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18283692A
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_18283681E
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_18283694A
        endif

		INSN_18283681E:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_182836875
        endif

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_18283696A
        endif

		INSN_182836875:
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1828368DB
        endif

		if (transitionAuthoring == 0)
            goto INSN_18283698A
        endif

		INSN_1828368DB:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18283692A:

		INSN_18283694A:

		INSN_18283696A:

		INSN_18283698A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18283655D
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_1828360F3
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_18283657D
        endif

		INSN_1828360F3:
		local1[1] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_182836142
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_18283659D
        endif

		INSN_182836142:
		local1[2] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransitionCheck()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828361A2
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828365BD
        endif

		INSN_1828361A2:
		local8[0] = behaviourTreeNodeAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = genericEnemyBehaviour.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828361FF
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828365DD
        endif

		INSN_1828361FF:
		local8[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TryFindServantRoamPathAuthoring tryFindServantRoamPathAuthoring = new ProjectM.Behaviours.TryFindServantRoamPathAuthoring()

		tryFindServantRoamPathAuthoring..ctor("TargetPosition", "PathRequestId") //(String outPosition, String outPathRequestEntityRegister)

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_1828362A2
        endif

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_1828365FD
        endif

		INSN_1828362A2:
		local19[0] = tryFindServantRoamPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18283630A
        endif

		if (transitionAuthoring == 0)
            goto INSN_18283661D
        endif

		INSN_18283630A:
		local19[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_182836367
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18283663D
        endif

		INSN_182836367:
		local18[0] = sequenceAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 10
		delayAuthoring.MaxTime = 10

		if (delayAuthoring == 0)
            goto INSN_18283665D
        endif
		local18[1] = delayAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18283644A
        endif

		if (selectorAuthoring == 0)
            goto INSN_18283667D
        endif

		INSN_18283644A:
		local17[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_1828364A1
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18283669D
        endif

		INSN_1828364A1:
		local8[2] = repeaterAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182836502
        endif

		if (parallelAuthoring == 0)
            goto INSN_1828366BD
        endif

		INSN_182836502:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_18283655D:

		INSN_18283657D:

		INSN_18283659D:

		INSN_1828365BD:

		INSN_1828365DD:

		INSN_1828365FD:

		INSN_18283661D:

		INSN_18283663D:

		INSN_18283665D:

		INSN_18283667D:

		INSN_18283669D:

		INSN_1828366BD:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring WalkToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x2000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18283759A
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_182836EE8
        endif

		if (pullPathAuthoring == 0)
            goto INSN_1828375BA
        endif

		INSN_182836EE8:
		local1[1] = pullPathAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local8 = 0

		setMoveSpeedAuthoring..ctor(local8) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_182836F3A
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1828375DA
        endif

		INSN_182836F3A:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransitionCheck()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182836F9A
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828375FA
        endif

		INSN_182836F9A:
		local9[0] = behaviourTreeNodeAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = genericEnemyBehaviour.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182836FF7
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18283761A
        endif

		INSN_182836FF7:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 3
		delayAuthoring.MaxTime = 3

		if (delayAuthoring == 0)
            goto INSN_18283763A
        endif
		local19[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPosition", "PathRequestId", 500) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_182837148
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_18283765A
        endif

		INSN_182837148:
		local23[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_18283719F
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_18283767A
        endif

		INSN_18283719F:
		local23[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1828371FB
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18283769A
        endif

		INSN_1828371FB:
		local22[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182837262
        endif

		if (transitionAuthoring == 0)
            goto INSN_1828376BA
        endif

		INSN_182837262:
		local22[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_1828372B6
        endif

		if (selectorAuthoring == 0)
            goto INSN_1828376DA
        endif

		INSN_1828372B6:
		local19[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_182837314
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_1828376FA
        endif

		INSN_182837314:
		local18[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local18) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18283736E
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18283771A
        endif

		INSN_18283736E:
		local9[2] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		if (constant127 != 0)
            goto INSN_1828373B2
        endif

		INSN_1828373B2:

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_18283773A
        endif
		local9[3] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local42 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local42, 2, local9) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182837455
        endif

		if (parallelAuthoring == 0)
            goto INSN_18283775A
        endif

		INSN_182837455:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = 5
		delayAuthoring2.MaxTime = 15

		if (delayAuthoring2 == 0)
            goto INSN_18283777A
        endif
		local1[4] = delayAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_18283753F
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18283779A
        endif

		INSN_18283753F:
		local1[5] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_18283759A:

		INSN_1828375BA:

		INSN_1828375DA:

		INSN_1828375FA:

		INSN_18283761A:

		INSN_18283763A:

		INSN_18283765A:

		INSN_18283767A:

		INSN_18283769A:

		INSN_1828376BA:

		INSN_1828376DA:

		INSN_1828376FA:

		INSN_18283771A:

		INSN_18283773A:

		INSN_18283775A:

		INSN_18283777A:

		INSN_18283779A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TeleportToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x4000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182836C9B
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("InteractPointPosition") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_182836B09
        endif

		if (teleportAuthoring == 0)
            goto INSN_182836CBB
        endif

		INSN_182836B09:
		local1[1] = teleportAuthoring
		ProjectM.Behaviours.LookAlongRotationAuthoring lookAlongRotationAuthoring = new ProjectM.Behaviours.LookAlongRotationAuthoring()

		lookAlongRotationAuthoring..ctor(True, "InteractPointRotation") //(Boolean succeedOnCompletion, String register)

		if (lookAlongRotationAuthoring == 0)
            goto INSN_182836B62
        endif

		if (lookAlongRotationAuthoring == 0)
            goto INSN_182836CDB
        endif

		INSN_182836B62:
		local1[2] = lookAlongRotationAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 15
		delayAuthoring.MaxTime = 15

		if (delayAuthoring == 0)
            goto INSN_182836CFB
        endif
		local1[3] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182836C4C
        endif

		if (transitionAuthoring == 0)
            goto INSN_182836D1B
        endif

		INSN_182836C4C:
		local1[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182836C9B:

		INSN_182836CBB:

		INSN_182836CDB:

		INSN_182836CFB:

		INSN_182836D1B:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1828359B1
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		ProjectM.RelocationSettingsAsset relocationSettings = genericEnemyBehaviour.RelocationSettings
		ulong local6 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GenericCombatBehaviour(True, local6, 3, relocationSettings) //(Boolean alertAllies, Boolean wallhack, Single leaveDelay_noAggro, RelocationSettingsAsset relocationSettings)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182835961
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828359D1
        endif

		INSN_182835961:
		local1[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1828359B1:

		INSN_1828359D1:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring CombatTransitionCheck()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring != 0)

		    if (hasAggroTargetMonitorAuthoring == 0)
                goto INSN_182835585
            endif
		endif
        
		local2[0] = hasAggroTargetMonitorAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828353D0
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828355A5
        endif

		INSN_1828353D0:
		local2[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18283542C
        endif

		if (selectorAuthoring == 0)
            goto INSN_1828355C5
        endif

		INSN_18283542C:
		local1[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_18283549B
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_1828355E5
        endif

		INSN_18283549B:
		local9[0] = hasAlertTargetMonitorAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.CombatTransition()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828354DE
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182835605
        endif

		INSN_1828354DE:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_182835531
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_182835625
        endif

		INSN_182835531:
		local1[1] = selectorAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182835585:

		INSN_1828355A5:

		INSN_1828355C5:

		INSN_1828355E5:

		INSN_182835605:

		INSN_182835625:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring CombatTransition()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor()
		currentPositionToBlackboardAuthoring.Register = "IdleDisruptedPos"

		if (currentPositionToBlackboardAuthoring != 0)
		    local1[0] = currentPositionToBlackboardAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring..ctor()

		    if (transitionAuthoring != 0)

		        if (transitionAuthoring == 0)
                    goto INSN_182835814
                endif
		    endif
            
		    local1[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_182835814:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring HealthRegAndDecay(System.Single healthFrequency, System.Single decayFrequency, System.Single decayDamagePercentage)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.IsServantDecayingInstantAuthoring isServantDecayingInstantAuthoring = new ProjectM.Behaviours.IsServantDecayingInstantAuthoring()

		isServantDecayingInstantAuthoring..ctor()

		if (isServantDecayingInstantAuthoring != 0)

		    if (isServantDecayingInstantAuthoring == 0)
                goto INSN_182835E54
            endif
		endif
        
		local5[0] = isServantDecayingInstantAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = decayFrequency
		delayAuthoring.MaxTime = decayFrequency

		if (delayAuthoring == 0)
            goto INSN_182835E74
        endif
		local5[1] = delayAuthoring
		ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring = new ProjectM.Behaviours.HealthChangePercentageAuthoring()
		decayFrequency = decayDamagePercentage

		healthChangePercentageAuthoring..ctor(decayFrequency) //(Single amount)

		if (healthChangePercentageAuthoring == 0)
            goto INSN_182835BE8
        endif

		if (healthChangePercentageAuthoring == 0)
            goto INSN_182835E94
        endif

		INSN_182835BE8:
		local5[2] = healthChangePercentageAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_182835C44
        endif

		if (sequenceAuthoring == 0)
            goto INSN_182835EB4
        endif

		INSN_182835C44:
		local4[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = healthFrequency
		delayAuthoring2.MaxTime = healthFrequency

		if (delayAuthoring2 == 0)
            goto INSN_182835ED4
        endif
		local14[0] = delayAuthoring2
		ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring2 = new ProjectM.Behaviours.HealthChangePercentageAuthoring()

		healthChangePercentageAuthoring2..ctor(0.009999999776482582) //(Single amount)

		if (healthChangePercentageAuthoring2 == 0)
            goto INSN_182835D3B
        endif

		if (healthChangePercentageAuthoring2 == 0)
            goto INSN_182835EF4
        endif

		INSN_182835D3B:
		local14[1] = healthChangePercentageAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_182835D8E
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_182835F14
        endif

		INSN_182835D8E:
		local4[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182835DEA
        endif

		if (selectorAuthoring == 0)
            goto INSN_182835F34
        endif

		INSN_182835DEA:
		local3[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local3) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		return repeaterAuthoring
		throw new System.NullReferenceException()

		INSN_182835E54:

		INSN_182835E74:

		INSN_182835E94:

		INSN_182835EB4:

		INSN_182835ED4:

		INSN_182835EF4:

		INSN_182835F14:

		INSN_182835F34:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	System.Void .ctor()
		this.DecayDamagePercentage = 0.00083333335
		this.DecayDamageFrequency = 1

		base..ctor()
		return


