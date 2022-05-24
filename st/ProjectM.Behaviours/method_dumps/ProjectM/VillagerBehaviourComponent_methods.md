Type: VillagerBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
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
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[8]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B75D44
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B75FB9
        endif

		INSN_180B75D44:
		local11[0] = behaviourTreeNodeAuthoring
		System.Single regenerateHealthPercentage = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency
		System.Single maxWanderDistanceFromHome = this.MaxWanderDistanceFromHome
		System.Single maxIdleChillTime = this.MaxIdleChillTime
		System.Single minIdleChillTime = this.MinIdleChillTime

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.GenericIdleBehaviour(minIdleChillTime, maxIdleChillTime, maxWanderDistanceFromHome, regenerateHealthFrequency, regenerateHealthPercentage) //(Single minIdleChillTime, Single maxIdleChillTime, Single maxWanderDistanceFromHome, Single regenerateHealthFrequency, Single regenerateHealthPercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B75DAA
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B75FD9
        endif

		INSN_180B75DAA:
		local11[1] = behaviourTreeNodeAuthoring2
		ulong local21 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.BehaviourTreeShared.GenericAlertBehaviour()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_180B75DEA
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_180B75FF9
        endif

		INSN_180B75DEA:
		local11[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.Combat()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_180B75E2D
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_180B76019
        endif

		INSN_180B75E2D:
		local11[3] = behaviourTreeNodeAuthoring4

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = this.Return()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_180B75E70
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_180B76039
        endif

		INSN_180B75E70:
		local11[4] = behaviourTreeNodeAuthoring5

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = this.Flee()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_180B75EB3
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_180B76059
        endif

		INSN_180B75EB3:
		local11[5] = behaviourTreeNodeAuthoring6

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = this.Cover()

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_180B75EF6
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_180B76079
        endif

		INSN_180B75EF6:
		local11[6] = behaviourTreeNodeAuthoring7
		System.Single regenerateHealthPercentage2 = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency2 = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.GenericFollowBehaviour(regenerateHealthFrequency2, regenerateHealthPercentage2, 1) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Single pathRecalculationFrequency)

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_180B75F49
        endif

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_180B76099
        endif

		INSN_180B75F49:
		local11[7] = behaviourTreeNodeAuthoring8
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring9 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring9
		throw new System.NullReferenceException()

		INSN_180B75FB9:

		INSN_180B75FD9:

		INSN_180B75FF9:

		INSN_180B76019:

		INSN_180B76039:

		INSN_180B76059:

		INSN_180B76079:

		INSN_180B76099:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180B78432
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor()
		spawnPositionToBlackboardAuthoring.Register = "HomePos"

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_180B78452
        endif
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor()
		spawnPositionToBlackboardAuthoring2.Register = "IdleDisruptedPos"

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_180B78472
        endif
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()
		transitionAuthoring.NewState = 2

		if (transitionAuthoring == 0)
            goto INSN_180B78492
        endif
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180B78432:

		INSN_180B78452:

		INSN_180B78472:

		INSN_180B78492:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		System.Single regenerateHealthPercentage = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency
		System.Single maxWanderDistanceFromHome = this.MaxWanderDistanceFromHome
		System.Single maxIdleChillTime = this.MaxIdleChillTime
		System.Single minIdleChillTime = this.MinIdleChillTime

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GenericIdleBehaviour(minIdleChillTime, maxIdleChillTime, maxWanderDistanceFromHome, regenerateHealthFrequency, regenerateHealthPercentage) //(Single minIdleChillTime, Single maxIdleChillTime, Single maxWanderDistanceFromHome, Single regenerateHealthFrequency, Single regenerateHealthPercentage)
		return behaviourTreeNodeAuthoring



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180B764CF
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor()
		trySetEntityToPrimaryAggroTargetAuthoring.Register = "TargetEntity"

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_180B764EF
        endif
		local1[1] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.SucceedAfterTicksAuthoring succeedAfterTicksAuthoring = new ProjectM.Behaviours.SucceedAfterTicksAuthoring()

		succeedAfterTicksAuthoring..ctor()
		succeedAfterTicksAuthoring.Ticks = 2

		if (succeedAfterTicksAuthoring == 0)
            goto INSN_180B7650F
        endif
		local1[2] = succeedAfterTicksAuthoring
		ProjectM.Behaviours.AlertAlliesAuthoring alertAlliesAuthoring = new ProjectM.Behaviours.AlertAlliesAuthoring()

		alertAlliesAuthoring..ctor()

		if (alertAlliesAuthoring == 0)
            goto INSN_180B76321
        endif

		if (alertAlliesAuthoring == 0)
            goto INSN_180B7652F
        endif

		INSN_180B76321:
		local1[3] = alertAlliesAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B76381
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B7654F
        endif

		INSN_180B76381:
		local10[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B763C4
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B7656F
        endif

		INSN_180B763C4:
		local10[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180B7658F
        endif
		local10[2] = transitionAuthoring
		ProjectM.Behaviours.RandomAuthoring randomAuthoring = new ProjectM.Behaviours.RandomAuthoring()

		randomAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (randomAuthoring == 0)
            goto INSN_180B7647B
        endif

		if (randomAuthoring == 0)
            goto INSN_180B765AF
        endif

		INSN_180B7647B:
		local1[4] = randomAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180B764CF:

		INSN_180B764EF:

		INSN_180B7650F:

		INSN_180B7652F:

		INSN_180B7654F:

		INSN_180B7656F:

		INSN_180B7658F:

		INSN_180B765AF:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TryTransitionToFlee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring != 0)

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_180B79140
            endif
		endif
        
		local2[0] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.Float_SetAuthoring float_SetAuthoring = new ProjectM.Behaviours.Float_SetAuthoring()

		float_SetAuthoring..ctor(10, "FleeDistance") //(Single value, String register)

		if (float_SetAuthoring == 0)
            goto INSN_180B78F5D
        endif

		if (float_SetAuthoring == 0)
            goto INSN_180B79160
        endif

		INSN_180B78F5D:
		local2[1] = float_SetAuthoring
		ProjectM.Behaviours.FindPathAwayFromPositionAuthoring findPathAwayFromPositionAuthoring = new ProjectM.Behaviours.FindPathAwayFromPositionAuthoring()

		findPathAwayFromPositionAuthoring..ctor("FleeDistance", "TargetPos", "PathRequestId") //(String targetDistanceRegister, String positionRegister, String pathRequestEntityRegister)

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_180B78FC8
        endif

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_180B79180
        endif

		INSN_180B78FC8:
		local2[2] = findPathAwayFromPositionAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180B791A0
        endif
		local2[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180B79088
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180B791C0
        endif

		INSN_180B79088:
		local1[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 32768

		if (transitionAuthoring2 == 0)
            goto INSN_180B791E0
        endif
		local1[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return selectorAuthoring
		throw new System.NullReferenceException()

		INSN_180B79140:

		INSN_180B79160:

		INSN_180B79180:

		INSN_180B791A0:

		INSN_180B791C0:

		INSN_180B791E0:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Return()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring != 0)

		    if (clearAggroAuthoring == 0)
                goto INSN_180B78BE9
            endif
		endif
        
		local1[0] = clearAggroAuthoring
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 64 = 64

		isInStateInstantAuthoring..ctor()

		if (isInStateInstantAuthoring == 0)
            goto INSN_180B7865C
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_180B78C09
        endif

		INSN_180B7865C:
		local1[1] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180B786B0
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180B78C29
        endif

		INSN_180B786B0:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_180B7870E
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_180B78C49
        endif

		INSN_180B7870E:
		local1[3] = copyFloat3Authoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ulong local13 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B78793
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B78C69
        endif

		INSN_180B78793:
		local12[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor()
		teleportAuthoring.PositionRegister = "TargetPos"

		if (teleportAuthoring == 0)
            goto INSN_180B78C89
        endif
		local12[1] = teleportAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180B7887B
        endif

		if (selectorAuthoring == 0)
            goto INSN_180B78CA9
        endif

		INSN_180B7887B:
		local11[0] = selectorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180B78CC9
        endif
		local11[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180B7893B
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180B78CE9
        endif

		INSN_180B7893B:
		local10[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180B789AB
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180B78D09
        endif

		INSN_180B789AB:
		local23[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local26 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(0.25, 0.25) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_180B78A23
        endif

		if (delayAuthoring == 0)
            goto INSN_180B78D29
        endif

		INSN_180B78A23:
		local26[0] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180B78D49
        endif
		local26[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local26) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180B78ADC
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180B78D69
        endif

		INSN_180B78ADC:
		local23[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_180B78B2F
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_180B78D89
        endif

		INSN_180B78B2F:
		local10[1] = selectorAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local36 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local36, 2, local10) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180B78B8F
        endif

		if (parallelAuthoring == 0)
            goto INSN_180B78DA9
        endif

		INSN_180B78B8F:
		local1[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_180B78BE9:

		INSN_180B78C09:

		INSN_180B78C29:

		INSN_180B78C49:

		INSN_180B78C69:

		INSN_180B78C89:

		INSN_180B78CA9:

		INSN_180B78CC9:

		INSN_180B78CE9:

		INSN_180B78D09:

		INSN_180B78D29:

		INSN_180B78D49:

		INSN_180B78D69:

		INSN_180B78D89:

		INSN_180B78DA9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(128, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180B77F34
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180B77922
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180B77F54
        endif

		INSN_180B77922:
		local1[1] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.AlertAlliesAuthoring alertAlliesAuthoring = new ProjectM.Behaviours.AlertAlliesAuthoring()

		alertAlliesAuthoring..ctor()

		if (alertAlliesAuthoring == 0)
            goto INSN_180B779A2
        endif

		if (alertAlliesAuthoring == 0)
            goto INSN_180B77F74
        endif

		INSN_180B779A2:
		local7[0] = alertAlliesAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local7) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180B77A03
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180B77F94
        endif

		INSN_180B77A03:
		local6[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180B77A77
        endif

		if (followPathAuthoring == 0)
            goto INSN_180B77FB4
        endif

		INSN_180B77A77:
		local12[0] = followPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180B77FD4
        endif
		local12[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180B77B30
        endif

		if (selectorAuthoring == 0)
            goto INSN_180B77FF4
        endif

		INSN_180B77B30:
		local6[1] = selectorAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local20 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local20, 2, local6) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180B77B8F
        endif

		if (parallelAuthoring == 0)
            goto INSN_180B78014
        endif

		INSN_180B77B8F:
		local1[2] = parallelAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_180B77BDE
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_180B78034
        endif

		INSN_180B77BDE:
		local1[3] = clearAggroAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 32768

		if (transitionAuthoring2 == 0)
            goto INSN_180B78054
        endif
		local1[4] = transitionAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local26 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local27 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local29 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		System.Single returnRange = this.ReturnRange
		ProjectM.Behaviours.IsWithinRangeInstantAuthoring isWithinRangeInstantAuthoring = new ProjectM.Behaviours.IsWithinRangeInstantAuthoring()

		isWithinRangeInstantAuthoring..ctor(returnRange, "IdleDisruptedPos") //(Single range, String register)

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_180B77D07
        endif

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_180B78074
        endif

		INSN_180B77D07:
		local29[0] = isWithinRangeInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local29) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_180B77D63
        endif

		if (inverterAuthoring == 0)
            goto INSN_180B78094
        endif

		INSN_180B77D63:
		local28[0] = inverterAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_180B780B4
        endif
		local28[1] = transitionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180B77E23
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180B780D4
        endif

		INSN_180B77E23:
		local27[0] = sequenceAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local27) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_180B77E80
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_180B780F4
        endif

		INSN_180B77E80:
		local26[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring2..ctor(1, local26) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180B77ED8
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180B78114
        endif

		INSN_180B77ED8:
		local1[5] = repeaterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_180B77F34:

		INSN_180B77F54:

		INSN_180B77F74:

		INSN_180B77F94:

		INSN_180B77FB4:

		INSN_180B77FD4:

		INSN_180B77FF4:

		INSN_180B78014:

		INSN_180B78034:

		INSN_180B78054:

		INSN_180B78074:

		INSN_180B78094:

		INSN_180B780B4:

		INSN_180B780D4:

		INSN_180B780F4:

		INSN_180B78114:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Cover()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x8000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180B773EF
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		elapsedTimeToBlackboardAuthoring..ctor("CoverTimeStart") //(String register)

		if (elapsedTimeToBlackboardAuthoring == 0)
            goto INSN_180B767D5
        endif

		if (elapsedTimeToBlackboardAuthoring == 0)
            goto INSN_180B7740F
        endif

		INSN_180B767D5:
		local1[1] = elapsedTimeToBlackboardAuthoring
		ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring randomDoubleToBlackboardAuthoring = new ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring()

		randomDoubleToBlackboardAuthoring..ctor()

		if (randomDoubleToBlackboardAuthoring == 0)
            goto INSN_180B7684E
        endif

		if (randomDoubleToBlackboardAuthoring == 0)
            goto INSN_180B7742F
        endif

		INSN_180B7684E:
		local1[2] = randomDoubleToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		System.Single returnRange = this.ReturnRange
		ProjectM.Behaviours.IsWithinRangeInstantAuthoring isWithinRangeInstantAuthoring = new ProjectM.Behaviours.IsWithinRangeInstantAuthoring()

		isWithinRangeInstantAuthoring..ctor(returnRange, "IdleDisruptedPos") //(Single range, String register)

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_180B768F3
        endif

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_180B7744F
        endif

		INSN_180B768F3:
		local12[0] = isWithinRangeInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_180B7694F
        endif

		if (inverterAuthoring == 0)
            goto INSN_180B7746F
        endif

		INSN_180B7694F:
		local11[0] = inverterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring timePassedSinceBlackboardInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring()

		timePassedSinceBlackboardInstantAuthoring..ctor("GeneratedCoverTimeLimit", "CoverTimeStart") //(String timeInSecondsRegister, String timeStampRegister)

		if (timePassedSinceBlackboardInstantAuthoring == 0)
            goto INSN_180B769DF
        endif

		if (timePassedSinceBlackboardInstantAuthoring == 0)
            goto INSN_180B7748F
        endif

		INSN_180B769DF:
		local19[0] = timePassedSinceBlackboardInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		System.Single fleeOrReturnRange = this.FleeOrReturnRange
		ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring trySetEntityToClosestWithRelationAuthoring = new ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring()

		trySetEntityToClosestWithRelationAuthoring..ctor()
		trySetEntityToClosestWithRelationAuthoring.OutRegister = "TargetEntity"
		trySetEntityToClosestWithRelationAuthoring.Relation = 1
		trySetEntityToClosestWithRelationAuthoring.RequireLineOfSight = True
		trySetEntityToClosestWithRelationAuthoring.MaxDistance = fleeOrReturnRange
		trySetEntityToClosestWithRelationAuthoring.IncludeSelf = False

		if (trySetEntityToClosestWithRelationAuthoring == 0)
            goto INSN_180B774AF
        endif
		local22[0] = trySetEntityToClosestWithRelationAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_180B76AF6
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_180B774CF
        endif

		INSN_180B76AF6:
		local19[1] = inverterAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()
		transitionAuthoring.NewState = 64

		if (transitionAuthoring == 0)
            goto INSN_180B774EF
        endif
		local19[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180B76BB8
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180B7750F
        endif

		INSN_180B76BB8:
		local18[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local18) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180B76C0F
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180B7752F
        endif

		INSN_180B76C0F:
		local11[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180B76C6D
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180B7754F
        endif

		INSN_180B76C6D:
		local10[0] = sequenceAuthoring2
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_180B76CC3
        endif

		if (succeederAuthoring == 0)
            goto INSN_180B7756F
        endif

		INSN_180B76CC3:
		local1[3] = succeederAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local38 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local39 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		timePassedSinceInstantAuthoring..ctor()
		timePassedSinceInstantAuthoring.Register = "CoverTimeStart"

		if (timePassedSinceInstantAuthoring == 0)
            goto INSN_180B7758F
        endif
		local40[0] = timePassedSinceInstantAuthoring
		ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring trySetEntityToClosestWithRelationAuthoring2 = new ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring()

		trySetEntityToClosestWithRelationAuthoring2..ctor()
		trySetEntityToClosestWithRelationAuthoring2.OutRegister = "TargetEntity"
		trySetEntityToClosestWithRelationAuthoring2.Relation = 1
		trySetEntityToClosestWithRelationAuthoring2.RequireLineOfSight = True
		trySetEntityToClosestWithRelationAuthoring2.MaxDistance = fleeOrReturnRange
		trySetEntityToClosestWithRelationAuthoring2.IncludeSelf = False

		if (trySetEntityToClosestWithRelationAuthoring2 == 0)
            goto INSN_180B775AF
        endif
		local40[1] = trySetEntityToClosestWithRelationAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = .TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B76E93
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180B775CF
        endif

		INSN_180B76E93:
		local40[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local40) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_180B76EEF
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_180B775EF
        endif

		INSN_180B76EEF:
		local39[0] = sequenceAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local39) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180B76F51
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180B7760F
        endif

		INSN_180B76F51:
		local38[0] = repeaterAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local51 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local52 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring timePassedSinceBlackboardInstantAuthoring2 = new ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring()

		timePassedSinceBlackboardInstantAuthoring2..ctor("GeneratedCoverTimeLimit", "CoverTimeStart") //(String timeInSecondsRegister, String timeStampRegister)

		if (timePassedSinceBlackboardInstantAuthoring2 == 0)
            goto INSN_180B76FE0
        endif

		if (timePassedSinceBlackboardInstantAuthoring2 == 0)
            goto INSN_180B7762F
        endif

		INSN_180B76FE0:
		local52[0] = timePassedSinceBlackboardInstantAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local55 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local56 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring trySetEntityToClosestWithRelationAuthoring3 = new ProjectM.Behaviours.TrySetEntityToClosestWithRelationAuthoring()

		trySetEntityToClosestWithRelationAuthoring3..ctor()
		trySetEntityToClosestWithRelationAuthoring3.OutRegister = "TargetEntity"
		trySetEntityToClosestWithRelationAuthoring3.Relation = 1
		trySetEntityToClosestWithRelationAuthoring3.RequireLineOfSight = True
		trySetEntityToClosestWithRelationAuthoring3.MaxDistance = fleeOrReturnRange
		trySetEntityToClosestWithRelationAuthoring3.IncludeSelf = False

		if (trySetEntityToClosestWithRelationAuthoring3 == 0)
            goto INSN_180B7764F
        endif
		local56[0] = trySetEntityToClosestWithRelationAuthoring3
		ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring entityInLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring()

		entityInLineOfSightInstantAuthoring..ctor("TargetEntity") //(String entityRegister)

		if (entityInLineOfSightInstantAuthoring == 0)
            goto INSN_180B7710F
        endif

		if (entityInLineOfSightInstantAuthoring == 0)
            goto INSN_180B7766F
        endif

		INSN_180B7710F:
		local56[1] = entityInLineOfSightInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = .TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B77157
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180B7768F
        endif

		INSN_180B77157:
		local56[2] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local56) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_180B771B3
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_180B776AF
        endif

		INSN_180B771B3:
		local55[0] = sequenceAuthoring4
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 64

		if (transitionAuthoring2 == 0)
            goto INSN_180B776CF
        endif
		local55[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local55) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180B7726C
        endif

		if (selectorAuthoring == 0)
            goto INSN_180B776EF
        endif

		INSN_180B7726C:
		local52[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local52) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_180B772CA
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_180B7770F
        endif

		INSN_180B772CA:
		local51[0] = sequenceAuthoring5
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring3..ctor(2, local51) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring3 == 0)
            goto INSN_180B77325
        endif

		if (repeaterAuthoring3 == 0)
            goto INSN_180B7772F
        endif

		INSN_180B77325:
		local38[1] = repeaterAuthoring3
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local74 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(local74, 1, local38) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180B77384
        endif

		if (parallelAuthoring == 0)
            goto INSN_180B7774F
        endif

		INSN_180B77384:
		local1[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring6
		throw new System.NullReferenceException()

		INSN_180B773EF:

		INSN_180B7740F:

		INSN_180B7742F:

		INSN_180B7744F:

		INSN_180B7746F:

		INSN_180B7748F:

		INSN_180B774AF:

		INSN_180B774CF:

		INSN_180B774EF:

		INSN_180B7750F:

		INSN_180B7752F:

		INSN_180B7754F:

		INSN_180B7756F:

		INSN_180B7758F:

		INSN_180B775AF:

		INSN_180B775CF:

		INSN_180B775EF:

		INSN_180B7760F:

		INSN_180B7762F:

		INSN_180B7764F:

		INSN_180B7766F:

		INSN_180B7768F:

		INSN_180B776AF:

		INSN_180B776CF:

		INSN_180B776EF:

		INSN_180B7770F:

		INSN_180B7772F:

		INSN_180B7774F:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	System.Void .ctor()
		this.RegenerateHealthPercentage = 0.2
		this.RegenerateHealthFrequency = 0.6
		this.MaxWanderDistanceFromHome = 4

		base..ctor()
		return


