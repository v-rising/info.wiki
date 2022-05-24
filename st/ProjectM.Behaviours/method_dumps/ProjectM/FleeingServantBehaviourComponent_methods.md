Type: FleeingServantBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent castOptionsOverride = this.CastOptionsOverride
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(castOptionsOverride, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour = this.GenericFleeingBehaviour
		endif
        
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(castOptionsOverride, local9) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_181042507
        endif
		ulong local11 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		INSN_181042507:

		System.Int32 guidHash = castOptionsOverride.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[7]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181042563
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181042777
        endif

		INSN_181042563:
		local15[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1810425A6
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181042797
        endif

		INSN_1810425A6:
		local15[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.WalkToDestination()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_1810425E9
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_1810427B7
        endif

		INSN_1810425E9:
		local15[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.TeleportToDestination()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18104262C
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1810427D7
        endif

		INSN_18104262C:
		local15[3] = behaviourTreeNodeAuthoring4
		ulong local24 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_18104266C
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_1810427F7
        endif

		INSN_18104266C:
		local15[4] = behaviourTreeNodeAuthoring5
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour2 = this.GenericFleeingBehaviour

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = genericFleeingBehaviour2.Combat()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_1810426B9
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_181042817
        endif

		INSN_1810426B9:
		local15[5] = behaviourTreeNodeAuthoring6

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = this.Flee()

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_1810426FC
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_181042837
        endif

		INSN_1810426FC:
		local15[6] = behaviourTreeNodeAuthoring7
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour3 = this.GenericFleeingBehaviour
		System.Boolean forceAimInMoveDirection = genericFleeingBehaviour3.ForceAimInMoveDirection

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring8
		throw new System.NullReferenceException()

		INSN_181042777:

		INSN_181042797:

		INSN_1810427B7:

		INSN_1810427D7:

		INSN_1810427F7:

		INSN_181042817:

		INSN_181042837:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1810440CA
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_181043FBE
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1810440EA
        endif

		INSN_181043FBE:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_181044015
        endif

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_18104410A
        endif

		INSN_181044015:
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18104407B
        endif

		if (transitionAuthoring == 0)
            goto INSN_18104412A
        endif

		INSN_18104407B:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1810440CA:

		INSN_1810440EA:

		INSN_18104410A:

		INSN_18104412A:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181043D00
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_1810438A3
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_181043D20
        endif

		INSN_1810438A3:
		local1[1] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_1810438F2
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_181043D40
        endif

		INSN_1810438F2:
		local1[2] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181043952
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181043D60
        endif

		INSN_181043952:
		local8[0] = behaviourTreeNodeAuthoring
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1810439A2
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181043D80
        endif

		INSN_1810439A2:
		local8[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local16 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TryFindServantRoamPathAuthoring tryFindServantRoamPathAuthoring = new ProjectM.Behaviours.TryFindServantRoamPathAuthoring()

		tryFindServantRoamPathAuthoring..ctor("TargetPosition", "PathRequestId") //(String outPosition, String outPathRequestEntityRegister)

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_181043A45
        endif

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_181043DA0
        endif

		INSN_181043A45:
		local18[0] = tryFindServantRoamPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_181043AAD
        endif

		if (transitionAuthoring == 0)
            goto INSN_181043DC0
        endif

		INSN_181043AAD:
		local18[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_181043B0A
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181043DE0
        endif

		INSN_181043B0A:
		local17[0] = sequenceAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 0.5
		delayAuthoring.MaxTime = 0.5

		if (delayAuthoring == 0)
            goto INSN_181043E00
        endif
		local17[1] = delayAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local17) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181043BED
        endif

		if (selectorAuthoring == 0)
            goto INSN_181043E20
        endif

		INSN_181043BED:
		local16[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local16) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_181043C44
        endif

		if (repeaterAuthoring == 0)
            goto INSN_181043E40
        endif

		INSN_181043C44:
		local8[2] = repeaterAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_181043CA5
        endif

		if (parallelAuthoring == 0)
            goto INSN_181043E60
        endif

		INSN_181043CA5:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_181043D00:

		INSN_181043D20:

		INSN_181043D40:

		INSN_181043D60:

		INSN_181043D80:

		INSN_181043DA0:

		INSN_181043DC0:

		INSN_181043DE0:

		INSN_181043E00:

		INSN_181043E20:

		INSN_181043E40:

		INSN_181043E60:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring WalkToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x2000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181044D2D
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_181044688
        endif

		if (pullPathAuthoring == 0)
            goto INSN_181044D4D
        endif

		INSN_181044688:
		local1[1] = pullPathAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local8 = 0

		setMoveSpeedAuthoring..ctor(local8) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1810446DA
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_181044D6D
        endif

		INSN_1810446DA:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18104473A
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181044D8D
        endif

		INSN_18104473A:
		local9[0] = behaviourTreeNodeAuthoring
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18104478A
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181044DAD
        endif

		INSN_18104478A:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 0.5
		delayAuthoring.MaxTime = 0.5

		if (delayAuthoring == 0)
            goto INSN_181044DCD
        endif
		local18[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPosition", "PathRequestId", 500) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_1810448DB
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_181044DED
        endif

		INSN_1810448DB:
		local22[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_181044932
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_181044E0D
        endif

		INSN_181044932:
		local22[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18104498E
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181044E2D
        endif

		INSN_18104498E:
		local21[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810449F5
        endif

		if (transitionAuthoring == 0)
            goto INSN_181044E4D
        endif

		INSN_1810449F5:
		local21[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local21) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181044A49
        endif

		if (selectorAuthoring == 0)
            goto INSN_181044E6D
        endif

		INSN_181044A49:
		local18[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_181044AA7
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_181044E8D
        endif

		INSN_181044AA7:
		local17[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_181044B01
        endif

		if (repeaterAuthoring == 0)
            goto INSN_181044EAD
        endif

		INSN_181044B01:
		local9[2] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_181044ECD
        endif
		local9[3] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local41 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local41, 2, local9) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_181044BE8
        endif

		if (parallelAuthoring == 0)
            goto INSN_181044EED
        endif

		INSN_181044BE8:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = 2
		delayAuthoring2.MaxTime = 6

		if (delayAuthoring2 == 0)
            goto INSN_181044F0D
        endif
		local1[4] = delayAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_181044CD2
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_181044F2D
        endif

		INSN_181044CD2:
		local1[5] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_181044D2D:

		INSN_181044D4D:

		INSN_181044D6D:

		INSN_181044D8D:

		INSN_181044DAD:

		INSN_181044DCD:

		INSN_181044DED:

		INSN_181044E0D:

		INSN_181044E2D:

		INSN_181044E4D:

		INSN_181044E6D:

		INSN_181044E8D:

		INSN_181044EAD:

		INSN_181044ECD:

		INSN_181044EED:

		INSN_181044F0D:

		INSN_181044F2D:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TeleportToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x4000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18104443B
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("InteractPointPosition") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_1810442A9
        endif

		if (teleportAuthoring == 0)
            goto INSN_18104445B
        endif

		INSN_1810442A9:
		local1[1] = teleportAuthoring
		ProjectM.Behaviours.LookAlongRotationAuthoring lookAlongRotationAuthoring = new ProjectM.Behaviours.LookAlongRotationAuthoring()

		lookAlongRotationAuthoring..ctor(True, "InteractPointRotation") //(Boolean succeedOnCompletion, String register)

		if (lookAlongRotationAuthoring == 0)
            goto INSN_181044302
        endif

		if (lookAlongRotationAuthoring == 0)
            goto INSN_18104447B
        endif

		INSN_181044302:
		local1[2] = lookAlongRotationAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 6
		delayAuthoring.MaxTime = 6

		if (delayAuthoring == 0)
            goto INSN_18104449B
        endif
		local1[3] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810443EC
        endif

		if (transitionAuthoring == 0)
            goto INSN_1810444BB
        endif

		INSN_1810443EC:
		local1[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18104443B:

		INSN_18104445B:

		INSN_18104447B:

		INSN_18104449B:

		INSN_1810444BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(128, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1810434E7
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor()
		currentPositionToBlackboardAuthoring.Register = "IdleDisruptedPos"

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_181043507
        endif
		local1[1] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_181042E71
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_181043527
        endif

		INSN_181042E71:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour = this.GenericFleeingBehaviour
		System.Single targetDistanceMax = genericFleeingBehaviour.TargetDistanceMax
		System.Single targetDistanceMin = genericFleeingBehaviour.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin, targetDistanceMax) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181042F0E
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181043547
        endif

		INSN_181042F0E:
		local10[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_181043567
        endif
		local10[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_181042FF2
        endif

		if (sequenceAuthoring == 0)
            goto INSN_181043587
        endif

		INSN_181042FF2:
		local9[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local9) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_181043053
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1810435A7
        endif

		INSN_181043053:
		local8[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour2 = this.GenericFleeingBehaviour
		System.Single updateFrequencyMin = genericFleeingBehaviour2.UpdateFrequencyMin
		System.Single updateFrequencyMax = genericFleeingBehaviour2.UpdateFrequencyMax
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = updateFrequencyMin
		delayAuthoring.MaxTime = updateFrequencyMax

		if (delayAuthoring == 0)
            goto INSN_1810435C7
        endif
		local24[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local30 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local31 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.TryGetAggroOrAlertTarget("TargetEntity") //(String sourceEntity)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1810431A8
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1810435E7
        endif

		INSN_1810431A8:
		local31[0] = behaviourTreeNodeAuthoring2
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour3 = this.GenericFleeingBehaviour
		System.Single targetDistanceMax2 = genericFleeingBehaviour3.TargetDistanceMax
		System.Single targetDistanceMin2 = genericFleeingBehaviour3.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin2, targetDistanceMax2) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181043200
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181043607
        endif

		INSN_181043200:
		local31[1] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local31) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18104325C
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_181043627
        endif

		INSN_18104325C:
		local30[0] = sequenceAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 64 = 64

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810432C3
        endif

		if (transitionAuthoring == 0)
            goto INSN_181043647
        endif

		INSN_1810432C3:
		local30[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local30) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181043317
        endif

		if (selectorAuthoring == 0)
            goto INSN_181043667
        endif

		INSN_181043317:
		local24[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_181043375
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_181043687
        endif

		INSN_181043375:
		local23[0] = sequenceAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local23) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_1810433CF
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_1810436A7
        endif

		INSN_1810433CF:
		local8[1] = repeaterAuthoring2
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour4 = this.GenericFleeingBehaviour
		System.Boolean alertAllies = genericFleeingBehaviour4.AlertAllies

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = ProjectM.BehaviourTreeShared.CreateAlertAlliesNode(alertAllies) //(Boolean alertAllies)

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_181043420
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1810436C7
        endif

		INSN_181043420:
		local8[2] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_181043481
        endif

		if (parallelAuthoring == 0)
            goto INSN_1810436E7
        endif

		INSN_181043481:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring4
		throw new System.NullReferenceException()

		INSN_1810434E7:

		INSN_181043507:

		INSN_181043527:

		INSN_181043547:

		INSN_181043567:

		INSN_181043587:

		INSN_1810435A7:

		INSN_1810435C7:

		INSN_1810435E7:

		INSN_181043607:

		INSN_181043627:

		INSN_181043647:

		INSN_181043667:

		INSN_181043687:

		INSN_1810436A7:

		INSN_1810436C7:

		INSN_1810436E7:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring CombatTransition()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring != 0)

		    if (hasAggroTargetMonitorAuthoring == 0)
                goto INSN_181042B80
            endif
		endif
        
		local2[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1810429A8
        endif

		if (transitionAuthoring == 0)
            goto INSN_181042BA0
        endif

		INSN_1810429A8:
		local2[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_181042A04
        endif

		if (selectorAuthoring == 0)
            goto INSN_181042BC0
        endif

		INSN_181042A04:
		local1[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_181042A73
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_181042BE0
        endif

		INSN_181042A73:
		local9[0] = hasAlertTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_181042AD9
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_181042C00
        endif

		INSN_181042AD9:
		local9[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_181042B2C
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_181042C20
        endif

		INSN_181042B2C:
		local1[1] = selectorAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_181042B80:

		INSN_181042BA0:

		INSN_181042BC0:

		INSN_181042BE0:

		INSN_181042C00:

		INSN_181042C20:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	System.Void .ctor()
		this.DecayDamagePercentage = 0.00083333335
		this.DecayDamageFrequency = 1
		this.RegenerateHealthPercentage = 0.00083333335
		this.RegenerateHealthFrequency = 1

		base..ctor()
		return


