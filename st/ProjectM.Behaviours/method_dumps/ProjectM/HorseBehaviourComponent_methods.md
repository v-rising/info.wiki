Type: HorseBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring != 0)

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_180CE9F88
            endif
		endif
        
		local3[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180CE9E99
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180CE9FA8
        endif

		INSN_180CE9E99:
		local3[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.Flee()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_180CE9EDC
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_180CE9FC8
        endif

		INSN_180CE9EDC:
		local3[2] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180CE9F34
        endif

		if (selectorAuthoring == 0)
            goto INSN_180CE9FE8
        endif

		INSN_180CE9F34:
		local2[0] = selectorAuthoring
		ProjectM.Behaviours.RootAuthoring rootAuthoring = new ProjectM.Behaviours.RootAuthoring()

		rootAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return rootAuthoring
		throw new System.NullReferenceException()

		INSN_180CE9F88:

		INSN_180CE9FA8:

		INSN_180CE9FC8:

		INSN_180CE9FE8:



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 0

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 2 = 2

		    transitionAuthoring..ctor(2, behaviourTreeNodeAuthoringArray2) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring != 0)

		        if (transitionAuthoring == 0)
                    goto INSN_180CEACB0
                endif
		    endif
            
		    local1[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_180CEACB0:



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 2

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.DamageTakenMonitorAuthoring damageTakenMonitorAuthoring = new ProjectM.Behaviours.DamageTakenMonitorAuthoring()
		    ulong local7 = 0

		    damageTakenMonitorAuthoring..ctor(local7, "TargetEntity", True) //(String amountRegister, String sourceRegister, Boolean invert)

		    if (damageTakenMonitorAuthoring != 0)

		        if (damageTakenMonitorAuthoring == 0)
                    goto INSN_180CEAAB9
                endif
		    endif
            
		    local5[0] = damageTakenMonitorAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor(128, behaviourTreeNodeAuthoringArray2) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_180CEA9F2
            endif

		    if (transitionAuthoring == 0)
                goto INSN_180CEAAD9
            endif

		    INSN_180CEA9F2:
		    local5[1] = transitionAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_180CEAA45
            endif

		    if (selectorAuthoring == 0)
                goto INSN_180CEAAF9
            endif

		    INSN_180CEAA45:
		    local1[1] = selectorAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_180CEAAB9:

		INSN_180CEAAD9:

		INSN_180CEAAF9:



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 128

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    setMoveSpeedAuthoring..ctor(behaviourTreeNodeAuthoringArray2) //(BehaviourTreeNodeAuthoring[] children)
		    setMoveSpeedAuthoring.Speed = 1

		    if (behaviourTreeNodeAuthoringArray2 == 0)
                goto INSN_180CEA6A0
            endif
		    local1[1] = setMoveSpeedAuthoring
		    System.Single fleeDistanceMax = this.FleeDistanceMax
		    System.Single fleeDistanceMin = this.FleeDistanceMin

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.GenericFleeingBehaviourComponent.RenewPath(fleeDistanceMin, fleeDistanceMax) //(Single minDistance, Single maxDistance)

		    if (behaviourTreeNodeAuthoring != 0)

		        if (behaviourTreeNodeAuthoring == 0)
                    goto INSN_180CEA6C0
                endif
		    endif
            
		    local1[2] = behaviourTreeNodeAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local13 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local16 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.DamageTakenMonitorAuthoring damageTakenMonitorAuthoring = new ProjectM.Behaviours.DamageTakenMonitorAuthoring()
		    ulong local18 = 0

		    damageTakenMonitorAuthoring..ctor(local18, "TargetEntity", True) //(String amountRegister, String sourceRegister, Boolean invert)

		    if (damageTakenMonitorAuthoring == 0)
                goto INSN_180CEA2D7
            endif

		    if (damageTakenMonitorAuthoring == 0)
                goto INSN_180CEA6E0
            endif

		    INSN_180CEA2D7:
		    local16[0] = damageTakenMonitorAuthoring
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local16) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_180CEA333
            endif

		    if (inverterAuthoring == 0)
                goto INSN_180CEA700
            endif

		    INSN_180CEA333:
		    local15[0] = inverterAuthoring
		    System.Single fleeDistanceMax2 = this.FleeDistanceMax
		    System.Single fleeDistanceMin2 = this.FleeDistanceMin

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.RenewPath(fleeDistanceMin2, fleeDistanceMax2) //(Single minDistance, Single maxDistance)

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_180CEA380
            endif

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_180CEA720
            endif

		    INSN_180CEA380:
		    local15[1] = behaviourTreeNodeAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_180CEA3DC
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_180CEA740
            endif

		    INSN_180CEA3DC:
		    local14[0] = sequenceAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_180CEA760
            endif
		    local13[0] = repeaterAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local30 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		    ulong local33 = 0

		    followPathAuthoring..ctor(local33) //(String pathRequestEntityRegister)

		    if (followPathAuthoring == 0)
                goto INSN_180CEA4AB
            endif

		    if (followPathAuthoring == 0)
                goto INSN_180CEA780
            endif

		    INSN_180CEA4AB:
		    local30[0] = followPathAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray3 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 2 = 2

		    transitionAuthoring..ctor(2, behaviourTreeNodeAuthoringArray3) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_180CEA511
            endif

		    if (transitionAuthoring == 0)
                goto INSN_180CEA7A0
            endif

		    INSN_180CEA511:
		    local30[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local30) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_180CEA564
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_180CEA7C0
            endif

		    INSN_180CEA564:
		    local13[1] = sequenceAuthoring2
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring..ctor(local13) //(BehaviourTreeNodeAuthoring[] children)
		    parallelAuthoring.SuccessPolicy = 0
		    parallelAuthoring.FailPolicy = 2

		    if (parallelAuthoring == 0)
                goto INSN_180CEA7E0
            endif
		    local12[0] = parallelAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring2..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring2.Policy = 2

		    if (repeaterAuthoring2 == 0)
                goto INSN_180CEA800
            endif
		    local1[3] = repeaterAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring3
		    throw new System.NullReferenceException()
		endif
        

		INSN_180CEA6A0:

		INSN_180CEA6C0:

		INSN_180CEA6E0:

		INSN_180CEA700:

		INSN_180CEA720:

		INSN_180CEA740:

		INSN_180CEA760:

		INSN_180CEA780:

		INSN_180CEA7A0:

		INSN_180CEA7C0:

		INSN_180CEA7E0:

		INSN_180CEA800:



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	System.Void .ctor()

		base..ctor()
		return


