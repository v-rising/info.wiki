Type: GenericFleeingBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent castOptionsPrefab = this.CastOptionsPrefab
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(castOptionsPrefab, local4) //(Object x, Object y)

		if (boolean != False)
		    ulong local6 = 0

		    System.Int64 workingSet = System.Environment.WorkingSet
		else
		    ProjectM.PrefabGuidComponent castOptionsPrefab2 = this.CastOptionsPrefab

		    System.Int32 guidHash = castOptionsPrefab2.GuidHash
		endif
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182847914
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182847AE8
        endif

		INSN_182847914:
		local11[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182847957
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182847B08
        endif

		INSN_182847957:
		local11[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.Combat()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18284799A
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182847B28
        endif

		INSN_18284799A:
		local11[2] = behaviourTreeNodeAuthoring3
		ulong local18 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1828479DA
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182847B48
        endif

		INSN_1828479DA:
		local11[3] = behaviourTreeNodeAuthoring4

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = this.Flee()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_182847A1D
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_182847B68
        endif

		INSN_182847A1D:
		local11[4] = behaviourTreeNodeAuthoring5

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = ProjectM.BehaviourTreeShared.GenericFollowBehaviour(0.20000000298023224, 0.6000000238418579, 1) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Single pathRecalculationFrequency)

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_182847A76
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_182847B88
        endif

		INSN_182847A76:
		local11[5] = behaviourTreeNodeAuthoring6
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)
		System.Boolean forceAimInMoveDirection = this.ForceAimInMoveDirection

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring7
		throw new System.NullReferenceException()

		INSN_182847AE8:

		INSN_182847B08:

		INSN_182847B28:

		INSN_182847B48:

		INSN_182847B68:

		INSN_182847B88:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182849292
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_18284918E
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1828492B2
        endif

		INSN_18284918E:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.InitializeGenericFleeingAuthoring initializeGenericFleeingAuthoring = new ProjectM.Behaviours.InitializeGenericFleeingAuthoring()

		initializeGenericFleeingAuthoring..ctor()

		if (initializeGenericFleeingAuthoring == 0)
            goto INSN_1828491DD
        endif

		if (initializeGenericFleeingAuthoring == 0)
            goto INSN_1828492D2
        endif

		INSN_1828491DD:
		local1[2] = initializeGenericFleeingAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182849243
        endif

		if (transitionAuthoring == 0)
            goto INSN_1828492F2
        endif

		INSN_182849243:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182849292:

		INSN_1828492B2:

		INSN_1828492D2:

		INSN_1828492F2:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182848EA8
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local6 = 0

		setMoveSpeedAuthoring..ctor(local6) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18284899B
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_182848EC8
        endif

		INSN_18284899B:
		local1[1] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		System.Single idleChillTimeMin = this.IdleChillTimeMin
		System.Single idleChillTimeMax = this.IdleChillTimeMax
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MaxTime = idleChillTimeMax
		delayAuthoring.MinTime = idleChillTimeMin

		if (delayAuthoring == 0)
            goto INSN_182848EE8
        endif
		local9[0] = delayAuthoring
		System.Single maxWanderDistanceFromHome = this.MaxWanderDistanceFromHome
		ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring setPosToRandomTileAroundBlackboardPosAuthoring = new ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring()

		setPosToRandomTileAroundBlackboardPosAuthoring..ctor(maxWanderDistanceFromHome, maxWanderDistanceFromHome, "HomePos", local17) //(Single minRadius, Single maxRadius, String inRegister, String outRegister)

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_182848AEB
        endif

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_182848F08
        endif

		INSN_182848AEB:
		local9[1] = setPosToRandomTileAroundBlackboardPosAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(10, 500) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182848B39
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182848F28
        endif

		INSN_182848B39:
		local9[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_182848B95
        endif

		if (sequenceAuthoring == 0)
            goto INSN_182848F48
        endif

		INSN_182848B95:
		local8[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local8) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182848BF6
        endif

		if (repeaterAuthoring == 0)
            goto INSN_182848F68
        endif

		INSN_182848BF6:
		local7[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local25 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.TryGetAggroOrAlertTarget("TargetEntity") //(String sourceEntity)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182848C6E
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182848F88
        endif

		INSN_182848C6E:
		local25[0] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182848CD6
        endif

		if (transitionAuthoring == 0)
            goto INSN_182848FA8
        endif

		INSN_182848CD6:
		local25[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local25) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_182848D33
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_182848FC8
        endif

		INSN_182848D33:
		local24[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local24) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_182848D8B
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_182848FE8
        endif

		INSN_182848D8B:
		local7[1] = repeaterAuthoring2
		ulong local34 = 0
		ulong local35 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.BehaviourTreeShared.RegenerateHealth(0.6000000238418579, 0.20000000298023224, local35, local34) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Int32 regenerateHealthAbsoluteValue, Boolean useAbsoluteRegenerateHealthValue)

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182848DE8
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182849008
        endif

		INSN_182848DE8:
		local7[2] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182848E49
        endif

		if (parallelAuthoring == 0)
            goto INSN_182849028
        endif

		INSN_182848E49:
		local1[2] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_182848EA8:

		INSN_182848EC8:

		INSN_182848EE8:

		INSN_182848F08:

		INSN_182848F28:

		INSN_182848F48:

		INSN_182848F68:

		INSN_182848F88:

		INSN_182848FA8:

		INSN_182848FC8:

		INSN_182848FE8:

		INSN_182849008:

		INSN_182849028:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182847D23
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182847CD8
        endif

		if (transitionAuthoring == 0)
            goto INSN_182847D43
        endif

		INSN_182847CD8:
		local1[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182847D23:

		INSN_182847D43:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(128, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1828485EA
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor()
		currentPositionToBlackboardAuthoring.Register = "IdleDisruptedPos"

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_18284860A
        endif
		local1[1] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_182847FA1
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18284862A
        endif

		INSN_182847FA1:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		System.Single targetDistanceMax = this.TargetDistanceMax
		System.Single targetDistanceMin = this.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin, targetDistanceMax) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182848033
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18284864A
        endif

		INSN_182848033:
		local10[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		if (constant59 != 0)
            goto INSN_182848077
        endif

		INSN_182848077:

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_18284866A
        endif
		local10[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_182848117
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18284868A
        endif

		INSN_182848117:
		local9[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local9) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182848178
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1828486AA
        endif

		INSN_182848178:
		local8[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		System.Single updateFrequencyMin = this.UpdateFrequencyMin
		System.Single updateFrequencyMax = this.UpdateFrequencyMax
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = updateFrequencyMin
		delayAuthoring.MaxTime = updateFrequencyMax

		if (delayAuthoring == 0)
            goto INSN_1828486CA
        endif
		local23[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local29 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.TryGetAggroOrAlertTarget("TargetEntity") //(String sourceEntity)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828482C2
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828486EA
        endif

		INSN_1828482C2:
		local29[0] = behaviourTreeNodeAuthoring2
		System.Single targetDistanceMax2 = this.TargetDistanceMax
		System.Single targetDistanceMin2 = this.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin2, targetDistanceMax2) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18284830F
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18284870A
        endif

		INSN_18284830F:
		local29[1] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local29) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18284836B
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18284872A
        endif

		INSN_18284836B:
		local28[0] = sequenceAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 64 = 64

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1828483D2
        endif

		if (transitionAuthoring == 0)
            goto INSN_18284874A
        endif

		INSN_1828483D2:
		local28[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182848426
        endif

		if (selectorAuthoring == 0)
            goto INSN_18284876A
        endif

		INSN_182848426:
		local23[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_182848484
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_18284878A
        endif

		INSN_182848484:
		local22[0] = sequenceAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local22) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_1828484DE
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_1828487AA
        endif

		INSN_1828484DE:
		local8[1] = repeaterAuthoring2
		System.Boolean alertAllies = this.AlertAllies

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = ProjectM.BehaviourTreeShared.CreateAlertAlliesNode(alertAllies) //(Boolean alertAllies)

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182848523
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1828487CA
        endif

		INSN_182848523:
		local8[2] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182848584
        endif

		if (parallelAuthoring == 0)
            goto INSN_1828487EA
        endif

		INSN_182848584:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring4
		throw new System.NullReferenceException()

		INSN_1828485EA:

		INSN_18284860A:

		INSN_18284862A:

		INSN_18284864A:

		INSN_18284866A:

		INSN_18284868A:

		INSN_1828486AA:

		INSN_1828486CA:

		INSN_1828486EA:

		INSN_18284870A:

		INSN_18284872A:

		INSN_18284874A:

		INSN_18284876A:

		INSN_18284878A:

		INSN_1828487AA:

		INSN_1828487CA:

		INSN_1828487EA:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring RenewPath(System.Single minDistance, System.Single maxDistance)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor()
		entityPositionToBlackboardAuthoring.InRegister = "TargetEntity"
		entityPositionToBlackboardAuthoring.OutRegister = "AvoidPos"

		if (entityPositionToBlackboardAuthoring != 0)
		    local2[0] = entityPositionToBlackboardAuthoring
		    ProjectM.Behaviours.FindFleeDistanceAuthoring findFleeDistanceAuthoring = new ProjectM.Behaviours.FindFleeDistanceAuthoring()

		    findFleeDistanceAuthoring..ctor()
		    findFleeDistanceAuthoring.AvoidPos = "AvoidPos"
		    findFleeDistanceAuthoring.MinDistance = minDistance
		    findFleeDistanceAuthoring.MaxDistance = maxDistance
		    findFleeDistanceAuthoring.OutRegister = "TargetDistance"

		    if (findFleeDistanceAuthoring == 0)
                goto INSN_1828496B5
            endif
		    local2[1] = findFleeDistanceAuthoring
		    ProjectM.Behaviours.FindPathAwayFromPositionAuthoring findPathAwayFromPositionAuthoring = new ProjectM.Behaviours.FindPathAwayFromPositionAuthoring()

		    findPathAwayFromPositionAuthoring..ctor()
		    findPathAwayFromPositionAuthoring.TargetDistanceRegister = "TargetDistance"
		    findPathAwayFromPositionAuthoring.PositionRegister = "AvoidPos"
		    findPathAwayFromPositionAuthoring.PathRequestEntityRegister = "PathRequestId"

		    if (findPathAwayFromPositionAuthoring == 0)
                goto INSN_1828496D5
            endif
		    local2[2] = findPathAwayFromPositionAuthoring
		    ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		    pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		    if (pullPathAuthoring != 0)

		        if (pullPathAuthoring == 0)
                    goto INSN_1828496F5
                endif
		    endif
            
		    local2[3] = pullPathAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_1828496B5:

		INSN_1828496D5:

		INSN_1828496F5:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring TryGetAggroOrAlertTarget(System.String sourceEntity)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor(sourceEntity) //(String register)

		if (trySetEntityToPrimaryAggroTargetAuthoring != 0)

		    if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
                goto INSN_182849800
            endif
		endif
        
		local1[0] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return selectorAuthoring
		throw new System.NullReferenceException()

		INSN_182849800:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericFleeingBehaviourComponent
	System.Void .ctor()
		this.AlertAllies = True

		base..ctor()
		return


