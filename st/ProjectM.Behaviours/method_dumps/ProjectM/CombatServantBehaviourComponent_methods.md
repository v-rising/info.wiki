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
            goto INSN_18103755E
        endif
		ulong local11 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		INSN_18103755E:

		System.Int32 guidHash = castOptionsOverride.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[7]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1810375BA
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181037905
        endif

		INSN_1810375BA:
		local15[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1810375FD
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181037925
        endif

		INSN_1810375FD:
		local15[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.WalkToDestination()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181037640
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181037945
        endif

		INSN_181037640:
		local15[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.TeleportToDestination()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_181037683
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_181037965
        endif

		INSN_181037683:
		local15[3] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local24) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_181037746
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_181037985
        endif

		INSN_181037746:
		local24[0] = isInStateInstantAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour2 = this.GenericEnemyBehaviour
		ProjectM.RelocationSettingsAsset relocationSettings = genericEnemyBehaviour2.RelocationSettings
		ulong local29 = 0
		ulong local30 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = ProjectM.BehaviourTreeShared.GenericCombatBehaviour(True, local30, 3, relocationSettings) //(Boolean alertAllies, Boolean wallhack, Single leaveDelay_noAggro, RelocationSettingsAsset relocationSettings)

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_1810377AA
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_1810379A5
        endif

		INSN_1810377AA:
		local24[1] = behaviourTreeNodeAuthoring5
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1810377FE
        endif

		if (sequenceAuthoring == 0)
            goto INSN_1810379C5
        endif

		INSN_1810377FE:
		local15[4] = sequenceAuthoring
		ulong local34 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_18103783E
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_1810379E5
        endif

		INSN_18103783E:
		local15[5] = behaviourTreeNodeAuthoring6
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour3 = this.GenericEnemyBehaviour
		System.Boolean alertAllies = genericEnemyBehaviour3.AlertAllies
		ProjectM.RelocationSettingsAsset relocationSettings2 = genericEnemyBehaviour3.RelocationSettings

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = ProjectM.BehaviourTreeShared.GenericCombatRelocateBehaviour(relocationSettings2, alertAllies) //(RelocationSettingsAsset relocationSettings, Boolean alertAllies)

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_181037894
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_181037A05
        endif

		INSN_181037894:
		local15[6] = behaviourTreeNodeAuthoring7
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring8
		throw new System.NullReferenceException()

		INSN_181037905:

		INSN_181037925:

		INSN_181037945:

		INSN_181037965:

		INSN_181037985:

		INSN_1810379A5:

		INSN_1810379C5:

		INSN_1810379E5:

		INSN_181037A05:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18103909A
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_181038F8E
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1810390BA
        endif

		INSN_181038F8E:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_181038FE5
        endif

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_1810390DA
        endif

		INSN_181038FE5:
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18103904B
        endif

		if (transitionAuthoring == 0)
            goto INSN_1810390FA
        endif

		INSN_18103904B:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18103909A:

		INSN_1810390BA:

		INSN_1810390DA:

		INSN_1810390FA:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181038CCD
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_181038863
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_181038CED
        endif

		INSN_181038863:
		local1[1] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_1810388B2
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_181038D0D
        endif

		INSN_1810388B2:
		local1[2] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransitionCheck()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181038912
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181038D2D
        endif

		INSN_181038912:
		local8[0] = behaviourTreeNodeAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = genericEnemyBehaviour.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18103896F
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181038D4D
        endif

		INSN_18103896F:
		local8[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TryFindServantRoamPathAuthoring tryFindServantRoamPathAuthoring = new ProjectM.Behaviours.TryFindServantRoamPathAuthoring()

		tryFindServantRoamPathAuthoring..ctor("TargetPosition", "PathRequestId") //(String outPosition, String outPathRequestEntityRegister)

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_181038A12
        endif

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_181038D6D
        endif

		INSN_181038A12:
		local19[0] = tryFindServantRoamPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_181038A7A
        endif

		if (transitionAuthoring == 0)
            goto INSN_181038D8D
        endif

		INSN_181038A7A:
		local19[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_181038AD7
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181038DAD
        endif

		INSN_181038AD7:
		local18[0] = sequenceAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 10
		delayAuthoring.MaxTime = 10

		if (delayAuthoring == 0)
            goto INSN_181038DCD
        endif
		local18[1] = delayAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181038BBA
        endif

		if (selectorAuthoring == 0)
            goto INSN_181038DED
        endif

		INSN_181038BBA:
		local17[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_181038C11
        endif

		if (repeaterAuthoring == 0)
            goto INSN_181038E0D
        endif

		INSN_181038C11:
		local8[2] = repeaterAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_181038C72
        endif

		if (parallelAuthoring == 0)
            goto INSN_181038E2D
        endif

		INSN_181038C72:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_181038CCD:

		INSN_181038CED:

		INSN_181038D0D:

		INSN_181038D2D:

		INSN_181038D4D:

		INSN_181038D6D:

		INSN_181038D8D:

		INSN_181038DAD:

		INSN_181038DCD:

		INSN_181038DED:

		INSN_181038E0D:

		INSN_181038E2D:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring WalkToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x2000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181039D0A
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_181039658
        endif

		if (pullPathAuthoring == 0)
            goto INSN_181039D2A
        endif

		INSN_181039658:
		local1[1] = pullPathAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local8 = 0

		setMoveSpeedAuthoring..ctor(local8) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1810396AA
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_181039D4A
        endif

		INSN_1810396AA:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransitionCheck()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18103970A
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181039D6A
        endif

		INSN_18103970A:
		local9[0] = behaviourTreeNodeAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = genericEnemyBehaviour.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181039767
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181039D8A
        endif

		INSN_181039767:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 3
		delayAuthoring.MaxTime = 3

		if (delayAuthoring == 0)
            goto INSN_181039DAA
        endif
		local19[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPosition", "PathRequestId", 500) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_1810398B8
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_181039DCA
        endif

		INSN_1810398B8:
		local23[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_18103990F
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_181039DEA
        endif

		INSN_18103990F:
		local23[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18103996B
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181039E0A
        endif

		INSN_18103996B:
		local22[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810399D2
        endif

		if (transitionAuthoring == 0)
            goto INSN_181039E2A
        endif

		INSN_1810399D2:
		local22[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181039A26
        endif

		if (selectorAuthoring == 0)
            goto INSN_181039E4A
        endif

		INSN_181039A26:
		local19[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_181039A84
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_181039E6A
        endif

		INSN_181039A84:
		local18[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local18) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_181039ADE
        endif

		if (repeaterAuthoring == 0)
            goto INSN_181039E8A
        endif

		INSN_181039ADE:
		local9[2] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_181039EAA
        endif
		local9[3] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local42 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local42, 2, local9) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_181039BC5
        endif

		if (parallelAuthoring == 0)
            goto INSN_181039ECA
        endif

		INSN_181039BC5:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = 5
		delayAuthoring2.MaxTime = 15

		if (delayAuthoring2 == 0)
            goto INSN_181039EEA
        endif
		local1[4] = delayAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_181039CAF
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_181039F0A
        endif

		INSN_181039CAF:
		local1[5] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_181039D0A:

		INSN_181039D2A:

		INSN_181039D4A:

		INSN_181039D6A:

		INSN_181039D8A:

		INSN_181039DAA:

		INSN_181039DCA:

		INSN_181039DEA:

		INSN_181039E0A:

		INSN_181039E2A:

		INSN_181039E4A:

		INSN_181039E6A:

		INSN_181039E8A:

		INSN_181039EAA:

		INSN_181039ECA:

		INSN_181039EEA:

		INSN_181039F0A:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TeleportToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x4000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18103940B
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("InteractPointPosition") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_181039279
        endif

		if (teleportAuthoring == 0)
            goto INSN_18103942B
        endif

		INSN_181039279:
		local1[1] = teleportAuthoring
		ProjectM.Behaviours.LookAlongRotationAuthoring lookAlongRotationAuthoring = new ProjectM.Behaviours.LookAlongRotationAuthoring()

		lookAlongRotationAuthoring..ctor(True, "InteractPointRotation") //(Boolean succeedOnCompletion, String register)

		if (lookAlongRotationAuthoring == 0)
            goto INSN_1810392D2
        endif

		if (lookAlongRotationAuthoring == 0)
            goto INSN_18103944B
        endif

		INSN_1810392D2:
		local1[2] = lookAlongRotationAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 15
		delayAuthoring.MaxTime = 15

		if (delayAuthoring == 0)
            goto INSN_18103946B
        endif
		local1[3] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810393BC
        endif

		if (transitionAuthoring == 0)
            goto INSN_18103948B
        endif

		INSN_1810393BC:
		local1[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18103940B:

		INSN_18103942B:

		INSN_18103944B:

		INSN_18103946B:

		INSN_18103948B:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181038121
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.GenericEnemyBehaviourComponent genericEnemyBehaviour = this.GenericEnemyBehaviour
		ProjectM.RelocationSettingsAsset relocationSettings = genericEnemyBehaviour.RelocationSettings
		ulong local6 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GenericCombatBehaviour(True, local6, 3, relocationSettings) //(Boolean alertAllies, Boolean wallhack, Single leaveDelay_noAggro, RelocationSettingsAsset relocationSettings)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1810380D1
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181038141
        endif

		INSN_1810380D1:
		local1[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_181038121:

		INSN_181038141:



	Generated Pseudocode:

	Declaring Type: ProjectM.CombatServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring CombatTransitionCheck()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring != 0)

		    if (hasAggroTargetMonitorAuthoring == 0)
                goto INSN_181037CF5
            endif
		endif
        
		local2[0] = hasAggroTargetMonitorAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181037B40
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181037D15
        endif

		INSN_181037B40:
		local2[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181037B9C
        endif

		if (selectorAuthoring == 0)
            goto INSN_181037D35
        endif

		INSN_181037B9C:
		local1[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_181037C0B
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_181037D55
        endif

		INSN_181037C0B:
		local9[0] = hasAlertTargetMonitorAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.CombatTransition()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181037C4E
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181037D75
        endif

		INSN_181037C4E:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_181037CA1
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_181037D95
        endif

		INSN_181037CA1:
		local1[1] = selectorAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_181037CF5:

		INSN_181037D15:

		INSN_181037D35:

		INSN_181037D55:

		INSN_181037D75:

		INSN_181037D95:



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
                    goto INSN_181037F84
                endif
		    endif
            
		    local1[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_181037F84:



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
                goto INSN_1810385C4
            endif
		endif
        
		local5[0] = isServantDecayingInstantAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = decayFrequency
		delayAuthoring.MaxTime = decayFrequency

		if (delayAuthoring == 0)
            goto INSN_1810385E4
        endif
		local5[1] = delayAuthoring
		ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring = new ProjectM.Behaviours.HealthChangePercentageAuthoring()
		decayFrequency = decayDamagePercentage

		healthChangePercentageAuthoring..ctor(decayFrequency) //(Single amount)

		if (healthChangePercentageAuthoring == 0)
            goto INSN_181038358
        endif

		if (healthChangePercentageAuthoring == 0)
            goto INSN_181038604
        endif

		INSN_181038358:
		local5[2] = healthChangePercentageAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1810383B4
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181038624
        endif

		INSN_1810383B4:
		local4[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = healthFrequency
		delayAuthoring2.MaxTime = healthFrequency

		if (delayAuthoring2 == 0)
            goto INSN_181038644
        endif
		local14[0] = delayAuthoring2
		ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring2 = new ProjectM.Behaviours.HealthChangePercentageAuthoring()

		healthChangePercentageAuthoring2..ctor(0.009999999776482582) //(Single amount)

		if (healthChangePercentageAuthoring2 == 0)
            goto INSN_1810384AB
        endif

		if (healthChangePercentageAuthoring2 == 0)
            goto INSN_181038664
        endif

		INSN_1810384AB:
		local14[1] = healthChangePercentageAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_1810384FE
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_181038684
        endif

		INSN_1810384FE:
		local4[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18103855A
        endif

		if (selectorAuthoring == 0)
            goto INSN_1810386A4
        endif

		INSN_18103855A:
		local3[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local3) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		return repeaterAuthoring
		throw new System.NullReferenceException()

		INSN_1810385C4:

		INSN_1810385E4:

		INSN_181038604:

		INSN_181038624:

		INSN_181038644:

		INSN_181038664:

		INSN_181038684:

		INSN_1810386A4:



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


