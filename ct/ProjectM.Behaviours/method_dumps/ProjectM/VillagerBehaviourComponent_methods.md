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
            goto INSN_18228AC74
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228AEE9
        endif

		INSN_18228AC74:
		local11[0] = behaviourTreeNodeAuthoring
		System.Single regenerateHealthPercentage = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency
		System.Single maxWanderDistanceFromHome = this.MaxWanderDistanceFromHome
		System.Single maxIdleChillTime = this.MaxIdleChillTime
		System.Single minIdleChillTime = this.MinIdleChillTime

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.GenericIdleBehaviour(minIdleChillTime, maxIdleChillTime, maxWanderDistanceFromHome, regenerateHealthFrequency, regenerateHealthPercentage) //(Single minIdleChillTime, Single maxIdleChillTime, Single maxWanderDistanceFromHome, Single regenerateHealthFrequency, Single regenerateHealthPercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228ACDA
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228AF09
        endif

		INSN_18228ACDA:
		local11[1] = behaviourTreeNodeAuthoring2
		ulong local21 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.BehaviourTreeShared.GenericAlertBehaviour()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18228AD1A
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18228AF29
        endif

		INSN_18228AD1A:
		local11[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.Combat()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18228AD5D
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18228AF49
        endif

		INSN_18228AD5D:
		local11[3] = behaviourTreeNodeAuthoring4

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = this.Return()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_18228ADA0
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_18228AF69
        endif

		INSN_18228ADA0:
		local11[4] = behaviourTreeNodeAuthoring5

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = this.Flee()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_18228ADE3
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_18228AF89
        endif

		INSN_18228ADE3:
		local11[5] = behaviourTreeNodeAuthoring6

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = this.Cover()

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_18228AE26
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_18228AFA9
        endif

		INSN_18228AE26:
		local11[6] = behaviourTreeNodeAuthoring7
		System.Single regenerateHealthPercentage2 = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency2 = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.GenericFollowBehaviour(regenerateHealthFrequency2, regenerateHealthPercentage2, 1) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Single pathRecalculationFrequency)

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_18228AE79
        endif

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_18228AFC9
        endif

		INSN_18228AE79:
		local11[7] = behaviourTreeNodeAuthoring8
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring9 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring9
		throw new System.NullReferenceException()

		INSN_18228AEE9:

		INSN_18228AF09:

		INSN_18228AF29:

		INSN_18228AF49:

		INSN_18228AF69:

		INSN_18228AF89:

		INSN_18228AFA9:

		INSN_18228AFC9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18228D362
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor()
		spawnPositionToBlackboardAuthoring.Register = "HomePos"

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_18228D382
        endif
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor()
		spawnPositionToBlackboardAuthoring2.Register = "IdleDisruptedPos"

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_18228D3A2
        endif
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()
		transitionAuthoring.NewState = 2

		if (transitionAuthoring == 0)
            goto INSN_18228D3C2
        endif
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18228D362:

		INSN_18228D382:

		INSN_18228D3A2:

		INSN_18228D3C2:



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
                goto INSN_18228B3FF
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor()
		trySetEntityToPrimaryAggroTargetAuthoring.Register = "TargetEntity"

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_18228B41F
        endif
		local1[1] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.SucceedAfterTicksAuthoring succeedAfterTicksAuthoring = new ProjectM.Behaviours.SucceedAfterTicksAuthoring()

		succeedAfterTicksAuthoring..ctor()
		succeedAfterTicksAuthoring.Ticks = 2

		if (succeedAfterTicksAuthoring == 0)
            goto INSN_18228B43F
        endif
		local1[2] = succeedAfterTicksAuthoring
		ProjectM.Behaviours.AlertAlliesAuthoring alertAlliesAuthoring = new ProjectM.Behaviours.AlertAlliesAuthoring()

		alertAlliesAuthoring..ctor()

		if (alertAlliesAuthoring == 0)
            goto INSN_18228B251
        endif

		if (alertAlliesAuthoring == 0)
            goto INSN_18228B45F
        endif

		INSN_18228B251:
		local1[3] = alertAlliesAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228B2B1
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228B47F
        endif

		INSN_18228B2B1:
		local10[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228B2F4
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228B49F
        endif

		INSN_18228B2F4:
		local10[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18228B4BF
        endif
		local10[2] = transitionAuthoring
		ProjectM.Behaviours.RandomAuthoring randomAuthoring = new ProjectM.Behaviours.RandomAuthoring()

		randomAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (randomAuthoring == 0)
            goto INSN_18228B3AB
        endif

		if (randomAuthoring == 0)
            goto INSN_18228B4DF
        endif

		INSN_18228B3AB:
		local1[4] = randomAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18228B3FF:

		INSN_18228B41F:

		INSN_18228B43F:

		INSN_18228B45F:

		INSN_18228B47F:

		INSN_18228B49F:

		INSN_18228B4BF:

		INSN_18228B4DF:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TryTransitionToFlee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring != 0)

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_18228E070
            endif
		endif
        
		local2[0] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.Float_SetAuthoring float_SetAuthoring = new ProjectM.Behaviours.Float_SetAuthoring()

		float_SetAuthoring..ctor(10, "FleeDistance") //(Single value, String register)

		if (float_SetAuthoring == 0)
            goto INSN_18228DE8D
        endif

		if (float_SetAuthoring == 0)
            goto INSN_18228E090
        endif

		INSN_18228DE8D:
		local2[1] = float_SetAuthoring
		ProjectM.Behaviours.FindPathAwayFromPositionAuthoring findPathAwayFromPositionAuthoring = new ProjectM.Behaviours.FindPathAwayFromPositionAuthoring()

		findPathAwayFromPositionAuthoring..ctor("FleeDistance", "TargetPos", "PathRequestId") //(String targetDistanceRegister, String positionRegister, String pathRequestEntityRegister)

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_18228DEF8
        endif

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_18228E0B0
        endif

		INSN_18228DEF8:
		local2[2] = findPathAwayFromPositionAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18228E0D0
        endif
		local2[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18228DFB8
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18228E0F0
        endif

		INSN_18228DFB8:
		local1[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 32768

		if (transitionAuthoring2 == 0)
            goto INSN_18228E110
        endif
		local1[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return selectorAuthoring
		throw new System.NullReferenceException()

		INSN_18228E070:

		INSN_18228E090:

		INSN_18228E0B0:

		INSN_18228E0D0:

		INSN_18228E0F0:

		INSN_18228E110:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Return()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring != 0)

		    if (clearAggroAuthoring == 0)
                goto INSN_18228DB19
            endif
		endif
        
		local1[0] = clearAggroAuthoring
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 64 = 64

		isInStateInstantAuthoring..ctor()

		if (isInStateInstantAuthoring == 0)
            goto INSN_18228D58C
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_18228DB39
        endif

		INSN_18228D58C:
		local1[1] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18228D5E0
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18228DB59
        endif

		INSN_18228D5E0:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_18228D63E
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_18228DB79
        endif

		INSN_18228D63E:
		local1[3] = copyFloat3Authoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ulong local13 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228D6C3
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228DB99
        endif

		INSN_18228D6C3:
		local12[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor()
		teleportAuthoring.PositionRegister = "TargetPos"

		if (teleportAuthoring == 0)
            goto INSN_18228DBB9
        endif
		local12[1] = teleportAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18228D7AB
        endif

		if (selectorAuthoring == 0)
            goto INSN_18228DBD9
        endif

		INSN_18228D7AB:
		local11[0] = selectorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18228DBF9
        endif
		local11[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18228D86B
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18228DC19
        endif

		INSN_18228D86B:
		local10[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_18228D8DB
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_18228DC39
        endif

		INSN_18228D8DB:
		local23[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local26 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(0.25, 0.25) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_18228D953
        endif

		if (delayAuthoring == 0)
            goto INSN_18228DC59
        endif

		INSN_18228D953:
		local26[0] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_18228DC79
        endif
		local26[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local26) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18228DA0C
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18228DC99
        endif

		INSN_18228DA0C:
		local23[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_18228DA5F
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_18228DCB9
        endif

		INSN_18228DA5F:
		local10[1] = selectorAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local36 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local36, 2, local10) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18228DABF
        endif

		if (parallelAuthoring == 0)
            goto INSN_18228DCD9
        endif

		INSN_18228DABF:
		local1[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_18228DB19:

		INSN_18228DB39:

		INSN_18228DB59:

		INSN_18228DB79:

		INSN_18228DB99:

		INSN_18228DBB9:

		INSN_18228DBD9:

		INSN_18228DBF9:

		INSN_18228DC19:

		INSN_18228DC39:

		INSN_18228DC59:

		INSN_18228DC79:

		INSN_18228DC99:

		INSN_18228DCB9:

		INSN_18228DCD9:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()

		if (constant1 == 0)
		endif
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(128, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_18228C7FE
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_18228CE64
        endif

		INSN_18228C7FE:
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18228C852
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18228CE84
        endif

		INSN_18228C852:
		local1[1] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.AlertAlliesAuthoring alertAlliesAuthoring = new ProjectM.Behaviours.AlertAlliesAuthoring()

		alertAlliesAuthoring..ctor()

		if (alertAlliesAuthoring == 0)
            goto INSN_18228C8D2
        endif

		if (alertAlliesAuthoring == 0)
            goto INSN_18228CEA4
        endif

		INSN_18228C8D2:
		local7[0] = alertAlliesAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local7) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18228C933
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18228CEC4
        endif

		INSN_18228C933:
		local6[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_18228C9A7
        endif

		if (followPathAuthoring == 0)
            goto INSN_18228CEE4
        endif

		INSN_18228C9A7:
		local12[0] = followPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18228CF04
        endif
		local12[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18228CA60
        endif

		if (selectorAuthoring == 0)
            goto INSN_18228CF24
        endif

		INSN_18228CA60:
		local6[1] = selectorAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local20 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local20, 2, local6) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18228CABF
        endif

		if (parallelAuthoring == 0)
            goto INSN_18228CF44
        endif

		INSN_18228CABF:
		local1[2] = parallelAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_18228CB0E
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_18228CF64
        endif

		INSN_18228CB0E:
		local1[3] = clearAggroAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 32768

		if (transitionAuthoring2 == 0)
            goto INSN_18228CF84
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
            goto INSN_18228CC37
        endif

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_18228CFA4
        endif

		INSN_18228CC37:
		local29[0] = isWithinRangeInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local29) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_18228CC93
        endif

		if (inverterAuthoring == 0)
            goto INSN_18228CFC4
        endif

		INSN_18228CC93:
		local28[0] = inverterAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_18228CFE4
        endif
		local28[1] = transitionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18228CD53
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18228D004
        endif

		INSN_18228CD53:
		local27[0] = sequenceAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local27) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_18228CDB0
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_18228D024
        endif

		INSN_18228CDB0:
		local26[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring2..ctor(1, local26) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18228CE08
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18228D044
        endif

		INSN_18228CE08:
		local1[5] = repeaterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_18228CE64:

		INSN_18228CE84:

		INSN_18228CEA4:

		INSN_18228CEC4:

		INSN_18228CEE4:

		INSN_18228CF04:

		INSN_18228CF24:

		INSN_18228CF44:

		INSN_18228CF64:

		INSN_18228CF84:

		INSN_18228CFA4:

		INSN_18228CFC4:

		INSN_18228CFE4:

		INSN_18228D004:

		INSN_18228D024:

		INSN_18228D044:



	Generated Pseudocode:

	Declaring Type: ProjectM.VillagerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Cover()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x8000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18228C31F
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		elapsedTimeToBlackboardAuthoring..ctor("CoverTimeStart") //(String register)

		if (elapsedTimeToBlackboardAuthoring == 0)
            goto INSN_18228B705
        endif

		if (elapsedTimeToBlackboardAuthoring == 0)
            goto INSN_18228C33F
        endif

		INSN_18228B705:
		local1[1] = elapsedTimeToBlackboardAuthoring
		ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring randomDoubleToBlackboardAuthoring = new ProjectM.Behaviours.RandomDoubleToBlackboardAuthoring()

		randomDoubleToBlackboardAuthoring..ctor()

		if (randomDoubleToBlackboardAuthoring == 0)
            goto INSN_18228B77E
        endif

		if (randomDoubleToBlackboardAuthoring == 0)
            goto INSN_18228C35F
        endif

		INSN_18228B77E:
		local1[2] = randomDoubleToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		System.Single returnRange = this.ReturnRange
		ProjectM.Behaviours.IsWithinRangeInstantAuthoring isWithinRangeInstantAuthoring = new ProjectM.Behaviours.IsWithinRangeInstantAuthoring()

		isWithinRangeInstantAuthoring..ctor(returnRange, "IdleDisruptedPos") //(Single range, String register)

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_18228B823
        endif

		if (isWithinRangeInstantAuthoring == 0)
            goto INSN_18228C37F
        endif

		INSN_18228B823:
		local12[0] = isWithinRangeInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_18228B87F
        endif

		if (inverterAuthoring == 0)
            goto INSN_18228C39F
        endif

		INSN_18228B87F:
		local11[0] = inverterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local19 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring timePassedSinceBlackboardInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring()

		timePassedSinceBlackboardInstantAuthoring..ctor("GeneratedCoverTimeLimit", "CoverTimeStart") //(String timeInSecondsRegister, String timeStampRegister)

		if (timePassedSinceBlackboardInstantAuthoring == 0)
            goto INSN_18228B90F
        endif

		if (timePassedSinceBlackboardInstantAuthoring == 0)
            goto INSN_18228C3BF
        endif

		INSN_18228B90F:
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
            goto INSN_18228C3DF
        endif
		local22[0] = trySetEntityToClosestWithRelationAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_18228BA26
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_18228C3FF
        endif

		INSN_18228BA26:
		local19[1] = inverterAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()
		transitionAuthoring.NewState = 64

		if (transitionAuthoring == 0)
            goto INSN_18228C41F
        endif
		local19[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local19) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18228BAE8
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18228C43F
        endif

		INSN_18228BAE8:
		local18[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local18) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18228BB3F
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18228C45F
        endif

		INSN_18228BB3F:
		local11[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18228BB9D
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18228C47F
        endif

		INSN_18228BB9D:
		local10[0] = sequenceAuthoring2
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_18228BBF3
        endif

		if (succeederAuthoring == 0)
            goto INSN_18228C49F
        endif

		INSN_18228BBF3:
		local1[3] = succeederAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local38 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local39 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		timePassedSinceInstantAuthoring..ctor()
		timePassedSinceInstantAuthoring.Register = "CoverTimeStart"

		if (timePassedSinceInstantAuthoring == 0)
            goto INSN_18228C4BF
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
            goto INSN_18228C4DF
        endif
		local40[1] = trySetEntityToClosestWithRelationAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = .TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228BDC3
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18228C4FF
        endif

		INSN_18228BDC3:
		local40[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local40) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_18228BE1F
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_18228C51F
        endif

		INSN_18228BE1F:
		local39[0] = sequenceAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local39) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18228BE81
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18228C53F
        endif

		INSN_18228BE81:
		local38[0] = repeaterAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local51 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local52 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring timePassedSinceBlackboardInstantAuthoring2 = new ProjectM.Behaviours.TimePassedSinceBlackboardInstantAuthoring()

		timePassedSinceBlackboardInstantAuthoring2..ctor("GeneratedCoverTimeLimit", "CoverTimeStart") //(String timeInSecondsRegister, String timeStampRegister)

		if (timePassedSinceBlackboardInstantAuthoring2 == 0)
            goto INSN_18228BF10
        endif

		if (timePassedSinceBlackboardInstantAuthoring2 == 0)
            goto INSN_18228C55F
        endif

		INSN_18228BF10:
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
            goto INSN_18228C57F
        endif
		local56[0] = trySetEntityToClosestWithRelationAuthoring3
		ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring entityInLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring()

		entityInLineOfSightInstantAuthoring..ctor("TargetEntity") //(String entityRegister)

		if (entityInLineOfSightInstantAuthoring == 0)
            goto INSN_18228C03F
        endif

		if (entityInLineOfSightInstantAuthoring == 0)
            goto INSN_18228C59F
        endif

		INSN_18228C03F:
		local56[1] = entityInLineOfSightInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = .TryTransitionToFlee()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228C087
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18228C5BF
        endif

		INSN_18228C087:
		local56[2] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local56) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_18228C0E3
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_18228C5DF
        endif

		INSN_18228C0E3:
		local55[0] = sequenceAuthoring4
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()
		transitionAuthoring2.NewState = 64

		if (transitionAuthoring2 == 0)
            goto INSN_18228C5FF
        endif
		local55[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local55) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18228C19C
        endif

		if (selectorAuthoring == 0)
            goto INSN_18228C61F
        endif

		INSN_18228C19C:
		local52[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local52) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_18228C1FA
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_18228C63F
        endif

		INSN_18228C1FA:
		local51[0] = sequenceAuthoring5
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring3..ctor(2, local51) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring3 == 0)
            goto INSN_18228C255
        endif

		if (repeaterAuthoring3 == 0)
            goto INSN_18228C65F
        endif

		INSN_18228C255:
		local38[1] = repeaterAuthoring3
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local74 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(local74, 1, local38) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18228C2B4
        endif

		if (parallelAuthoring == 0)
            goto INSN_18228C67F
        endif

		INSN_18228C2B4:
		local1[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring6
		throw new System.NullReferenceException()

		INSN_18228C31F:

		INSN_18228C33F:

		INSN_18228C35F:

		INSN_18228C37F:

		INSN_18228C39F:

		INSN_18228C3BF:

		INSN_18228C3DF:

		INSN_18228C3FF:

		INSN_18228C41F:

		INSN_18228C43F:

		INSN_18228C45F:

		INSN_18228C47F:

		INSN_18228C49F:

		INSN_18228C4BF:

		INSN_18228C4DF:

		INSN_18228C4FF:

		INSN_18228C51F:

		INSN_18228C53F:

		INSN_18228C55F:

		INSN_18228C57F:

		INSN_18228C59F:

		INSN_18228C5BF:

		INSN_18228C5DF:

		INSN_18228C5FF:

		INSN_18228C61F:

		INSN_18228C63F:

		INSN_18228C65F:

		INSN_18228C67F:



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


