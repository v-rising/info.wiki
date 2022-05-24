Type: HorseBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring != 0)

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_182457C88
            endif
		endif
        
		local3[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182457B99
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182457CA8
        endif

		INSN_182457B99:
		local3[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.Flee()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182457BDC
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182457CC8
        endif

		INSN_182457BDC:
		local3[2] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182457C34
        endif

		if (selectorAuthoring == 0)
            goto INSN_182457CE8
        endif

		INSN_182457C34:
		local2[0] = selectorAuthoring
		ProjectM.Behaviours.RootAuthoring rootAuthoring = new ProjectM.Behaviours.RootAuthoring()

		rootAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return rootAuthoring
		throw new System.NullReferenceException()

		INSN_182457C88:

		INSN_182457CA8:

		INSN_182457CC8:

		INSN_182457CE8:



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
                    goto INSN_1824589B0
                endif
		    endif
            
		    local1[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_1824589B0:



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
                    goto INSN_1824587B9
                endif
		    endif
            
		    local5[0] = damageTakenMonitorAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor(128, behaviourTreeNodeAuthoringArray2) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_1824586F2
            endif

		    if (transitionAuthoring == 0)
                goto INSN_1824587D9
            endif

		    INSN_1824586F2:
		    local5[1] = transitionAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_182458745
            endif

		    if (selectorAuthoring == 0)
                goto INSN_1824587F9
            endif

		    INSN_182458745:
		    local1[1] = selectorAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_1824587B9:

		INSN_1824587D9:

		INSN_1824587F9:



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
                goto INSN_1824583A0
            endif
		    local1[1] = setMoveSpeedAuthoring
		    System.Single fleeDistanceMax = this.FleeDistanceMax
		    System.Single fleeDistanceMin = this.FleeDistanceMin

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.GenericFleeingBehaviourComponent.RenewPath(fleeDistanceMin, fleeDistanceMax) //(Single minDistance, Single maxDistance)

		    if (behaviourTreeNodeAuthoring != 0)

		        if (behaviourTreeNodeAuthoring == 0)
                    goto INSN_1824583C0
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
                goto INSN_182457FD7
            endif

		    if (damageTakenMonitorAuthoring == 0)
                goto INSN_1824583E0
            endif

		    INSN_182457FD7:
		    local16[0] = damageTakenMonitorAuthoring
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local16) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_182458033
            endif

		    if (inverterAuthoring == 0)
                goto INSN_182458400
            endif

		    INSN_182458033:
		    local15[0] = inverterAuthoring
		    System.Single fleeDistanceMax2 = this.FleeDistanceMax
		    System.Single fleeDistanceMin2 = this.FleeDistanceMin

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.RenewPath(fleeDistanceMin2, fleeDistanceMax2) //(Single minDistance, Single maxDistance)

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_182458080
            endif

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_182458420
            endif

		    INSN_182458080:
		    local15[1] = behaviourTreeNodeAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_1824580DC
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_182458440
            endif

		    INSN_1824580DC:
		    local14[0] = sequenceAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_182458460
            endif
		    local13[0] = repeaterAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local30 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		    ulong local33 = 0

		    followPathAuthoring..ctor(local33) //(String pathRequestEntityRegister)

		    if (followPathAuthoring == 0)
                goto INSN_1824581AB
            endif

		    if (followPathAuthoring == 0)
                goto INSN_182458480
            endif

		    INSN_1824581AB:
		    local30[0] = followPathAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray3 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 2 = 2

		    transitionAuthoring..ctor(2, behaviourTreeNodeAuthoringArray3) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_182458211
            endif

		    if (transitionAuthoring == 0)
                goto INSN_1824584A0
            endif

		    INSN_182458211:
		    local30[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local30) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_182458264
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_1824584C0
            endif

		    INSN_182458264:
		    local13[1] = sequenceAuthoring2
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring..ctor(local13) //(BehaviourTreeNodeAuthoring[] children)
		    parallelAuthoring.SuccessPolicy = 0
		    parallelAuthoring.FailPolicy = 2

		    if (parallelAuthoring == 0)
                goto INSN_1824584E0
            endif
		    local12[0] = parallelAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring2..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring2.Policy = 2

		    if (repeaterAuthoring2 == 0)
                goto INSN_182458500
            endif
		    local1[3] = repeaterAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring3
		    throw new System.NullReferenceException()
		endif
        

		INSN_1824583A0:

		INSN_1824583C0:

		INSN_1824583E0:

		INSN_182458400:

		INSN_182458420:

		INSN_182458440:

		INSN_182458460:

		INSN_182458480:

		INSN_1824584A0:

		INSN_1824584C0:

		INSN_1824584E0:

		INSN_182458500:



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.HorseBehaviourComponent
	System.Void .ctor()

		base..ctor()
		return


