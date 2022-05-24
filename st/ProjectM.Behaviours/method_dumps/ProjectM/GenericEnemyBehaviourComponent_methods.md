Type: GenericEnemyBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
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
            goto INSN_1810497E4
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181049A3F
        endif

		INSN_1810497E4:
		local11[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181049830
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_181049A5F
        endif

		INSN_181049830:
		local11[1] = behaviourTreeNodeAuthoring2
		ulong local15 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.BehaviourTreeShared.GenericAlertBehaviour()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181049870
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_181049A7F
        endif

		INSN_181049870:
		local11[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.Combat()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_1810498B3
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_181049A9F
        endif

		INSN_1810498B3:
		local11[3] = behaviourTreeNodeAuthoring4
		ulong local19 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_1810498F3
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_181049ABF
        endif

		INSN_1810498F3:
		local11[4] = behaviourTreeNodeAuthoring5
		ulong local21 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = ProjectM.BehaviourTreeShared.GenericImprisonedBehaviour()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_181049933
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_181049ADF
        endif

		INSN_181049933:
		local11[5] = behaviourTreeNodeAuthoring6
		System.Single regenerateHealthPercentage = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = ProjectM.BehaviourTreeShared.GenericFollowBehaviour(regenerateHealthFrequency, regenerateHealthPercentage, 1) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Single pathRecalculationFrequency)

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_181049986
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_181049AFF
        endif

		INSN_181049986:
		local11[6] = behaviourTreeNodeAuthoring7
		System.Boolean alertAllies = this.AlertAllies
		ProjectM.RelocationSettingsAsset relocationSettings = this.RelocationSettings

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.GenericCombatRelocateBehaviour(relocationSettings, alertAllies) //(RelocationSettingsAsset relocationSettings, Boolean alertAllies)

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_1810499CF
        endif

		if (behaviourTreeNodeAuthoring8 == 0)
            goto INSN_181049B1F
        endif

		INSN_1810499CF:
		local11[7] = behaviourTreeNodeAuthoring8
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring9 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring9
		throw new System.NullReferenceException()

		INSN_181049A3F:

		INSN_181049A5F:

		INSN_181049A7F:

		INSN_181049A9F:

		INSN_181049ABF:

		INSN_181049ADF:

		INSN_181049AFF:

		INSN_181049B1F:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181049F7A
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_181049E6E
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_181049F9A
        endif

		INSN_181049E6E:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_181049EC5
        endif

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_181049FBA
        endif

		INSN_181049EC5:
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_181049F2B
        endif

		if (transitionAuthoring == 0)
            goto INSN_181049FDA
        endif

		INSN_181049F2B:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_181049F7A:

		INSN_181049F9A:

		INSN_181049FBA:

		INSN_181049FDA:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		System.Single regenerateHealthPercentage = this.RegenerateHealthPercentage
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency
		System.Single maxWanderDistanceFromHome = this.MaxWanderDistanceFromHome
		System.Single maxIdleChillTime = this.MaxIdleChillTime
		System.Single minIdleChillTime = this.MinIdleChillTime

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GenericIdleBehaviour(minIdleChillTime, maxIdleChillTime, maxWanderDistanceFromHome, regenerateHealthFrequency, regenerateHealthPercentage) //(Single minIdleChillTime, Single maxIdleChillTime, Single maxWanderDistanceFromHome, Single regenerateHealthFrequency, Single regenerateHealthPercentage)
		return behaviourTreeNodeAuthoring



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_181049CA5
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.RelocationSettingsAsset relocationSettings = this.RelocationSettings
		System.Single leaveCombatDelay_NoAggro = this.LeaveCombatDelay_NoAggro
		System.Boolean wallhack = this.Wallhack
		System.Boolean alertAllies = this.AlertAllies

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GenericCombatBehaviour(alertAllies, wallhack, leaveCombatDelay_NoAggro, relocationSettings) //(Boolean alertAllies, Boolean wallhack, Single leaveDelay_noAggro, RelocationSettingsAsset relocationSettings)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181049C55
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_181049CC5
        endif

		INSN_181049C55:
		local1[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_181049CA5:

		INSN_181049CC5:



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.GenericEnemyBehaviourComponent
	System.Void .ctor()
		this.RegenerateHealthPercentage = 0.00083333335
		this.RegenerateHealthFrequency = 1
		this.MaxWanderDistanceFromHome = 4
		this.LeaveCombatDelay_NoAggro = 3
		this.AlertAllies = True

		base..ctor()
		return


