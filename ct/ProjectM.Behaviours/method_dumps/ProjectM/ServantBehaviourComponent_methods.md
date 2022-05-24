Type: ServantBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring != 0)

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_18246A3BB
            endif
		endif
        
		local3[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.FindWorkstation()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18246A289
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18246A3DB
        endif

		INSN_18246A289:
		local3[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.WalkToWorkstation()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18246A2CC
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18246A3FB
        endif

		INSN_18246A2CC:
		local3[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.TeleportToWorkstation()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18246A30F
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18246A41B
        endif

		INSN_18246A30F:
		local3[3] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18246A367
        endif

		if (selectorAuthoring == 0)
            goto INSN_18246A43B
        endif

		INSN_18246A367:
		local2[0] = selectorAuthoring
		ProjectM.Behaviours.RootAuthoring rootAuthoring = new ProjectM.Behaviours.RootAuthoring()

		rootAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return rootAuthoring
		throw new System.NullReferenceException()

		INSN_18246A3BB:

		INSN_18246A3DB:

		INSN_18246A3FB:

		INSN_18246A41B:

		INSN_18246A43B:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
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

		    transitionAuthoring..ctor(0x1000, behaviourTreeNodeAuthoringArray2) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring != 0)

		        if (transitionAuthoring == 0)
                    goto INSN_18246AAC1
                endif
		    endif
            
		    local1[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_18246AAC1:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring FindWorkstation()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 4096

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.TryFindServantRoamPathAuthoring tryFindServantRoamPathAuthoring = new ProjectM.Behaviours.TryFindServantRoamPathAuthoring()

		    tryFindServantRoamPathAuthoring..ctor("TargetPosition", "PathRequestId") //(String outPosition, String outPathRequestEntityRegister)

		    if (tryFindServantRoamPathAuthoring != 0)

		        if (tryFindServantRoamPathAuthoring == 0)
                    goto INSN_18246A862
                endif
		    endif
            
		    local7[0] = tryFindServantRoamPathAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor(0x2000, behaviourTreeNodeAuthoringArray2) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_18246A682
            endif

		    if (transitionAuthoring == 0)
                goto INSN_18246A882
            endif

		    INSN_18246A682:
		    local7[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_18246A6DF
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_18246A8A2
            endif

		    INSN_18246A6DF:
		    local6[0] = sequenceAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(0.5, 0.5) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_18246A73A
            endif

		    if (delayAuthoring == 0)
                goto INSN_18246A8C2
            endif

		    INSN_18246A73A:
		    local6[1] = delayAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_18246A796
            endif

		    if (selectorAuthoring == 0)
                goto INSN_18246A8E2
            endif

		    INSN_18246A796:
		    local5[0] = selectorAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_18246A902
            endif
		    local1[1] = repeaterAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring2
		    throw new System.NullReferenceException()
		endif
        

		INSN_18246A862:

		INSN_18246A882:

		INSN_18246A8A2:

		INSN_18246A8C2:

		INSN_18246A8E2:

		INSN_18246A902:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring WalkToWorkstation()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 8192

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    pullPathAuthoring..ctor(behaviourTreeNodeAuthoringArray2) //(BehaviourTreeNodeAuthoring[] children)
		    pullPathAuthoring.PathRequestEntityRegister = "PathRequestId"

		    if (behaviourTreeNodeAuthoringArray2 == 0)
                goto INSN_18246B6C8
            endif
		    local1[1] = pullPathAuthoring
		    ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray3 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    setMoveSpeedAuthoring..ctor(behaviourTreeNodeAuthoringArray3) //(BehaviourTreeNodeAuthoring[] children)
		    ulong local11 = 0
		    setMoveSpeedAuthoring.Speed = local11

		    if (behaviourTreeNodeAuthoringArray3 == 0)
                goto INSN_18246B6E8
            endif
		    local1[2] = setMoveSpeedAuthoring
		    System.Int32 2 = 2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[0]
		    System.Int32 1 = 1
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local13 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[0]
		    System.Int32 2 = 2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[0]
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(0.5, 0.5) //(Single minTime, Single maxTime)

		    if (delayAuthoring != 0)

		        if (delayAuthoring == 0)
                    goto INSN_18246B708
                endif
		    endif
            
		    local14[0] = delayAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		    findPathToPositionAuthoring..ctor("TargetPosition", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_18246B24B
            endif

		    if (findPathToPositionAuthoring == 0)
                goto INSN_18246B728
            endif

		    INSN_18246B24B:
		    local18[0] = findPathToPositionAuthoring
		    ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray4 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    pullPathAuthoring2..ctor(behaviourTreeNodeAuthoringArray4) //(BehaviourTreeNodeAuthoring[] children)
		    pullPathAuthoring2.PathRequestEntityRegister = "PathRequestId"

		    if (behaviourTreeNodeAuthoringArray4 == 0)
                goto INSN_18246B748
            endif
		    local18[1] = pullPathAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_18246B333
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_18246B768
            endif

		    INSN_18246B333:
		    local17[0] = sequenceAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray5 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor(0x1000, behaviourTreeNodeAuthoringArray5) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_18246B39A
            endif

		    if (transitionAuthoring == 0)
                goto INSN_18246B788
            endif

		    INSN_18246B39A:
		    local17[1] = transitionAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local17) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_18246B3ED
            endif

		    if (selectorAuthoring == 0)
                goto INSN_18246B7A8
            endif

		    INSN_18246B3ED:
		    local14[1] = selectorAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_18246B44B
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_18246B7C8
            endif

		    INSN_18246B44B:
		    local13[0] = sequenceAuthoring2
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local13) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_18246B7E8
            endif
		    local12[0] = repeaterAuthoring
		    ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		    ulong local36 = 0

		    followPathAuthoring..ctor(local36) //(String pathRequestEntityRegister)

		    if (followPathAuthoring == 0)
                goto INSN_18246B4FF
            endif

		    if (followPathAuthoring == 0)
                goto INSN_18246B808
            endif

		    INSN_18246B4FF:
		    local12[1] = followPathAuthoring
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)
		    parallelAuthoring.SuccessPolicy = 0
		    parallelAuthoring.FailPolicy = 2

		    if (parallelAuthoring == 0)
                goto INSN_18246B828
            endif
		    local1[3] = parallelAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring2..ctor(0.5, 0.5) //(Single minTime, Single maxTime)

		    if (delayAuthoring2 == 0)
                goto INSN_18246B5D8
            endif

		    if (delayAuthoring2 == 0)
                goto INSN_18246B848
            endif

		    INSN_18246B5D8:
		    local1[4] = delayAuthoring2

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray6 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring2..ctor(0x1000, behaviourTreeNodeAuthoringArray6) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring2 == 0)
                goto INSN_18246B63F
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_18246B868
            endif

		    INSN_18246B63F:
		    local1[5] = transitionAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring3
		    throw new System.NullReferenceException()
		endif
        

		INSN_18246B6C8:

		INSN_18246B6E8:

		INSN_18246B708:

		INSN_18246B728:

		INSN_18246B748:

		INSN_18246B768:

		INSN_18246B788:

		INSN_18246B7A8:

		INSN_18246B7C8:

		INSN_18246B7E8:

		INSN_18246B808:

		INSN_18246B828:

		INSN_18246B848:

		INSN_18246B868:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TeleportToWorkstation()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 16384

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		    teleportAuthoring..ctor("InteractPointPosition") //(String positionRegister)

		    if (teleportAuthoring != 0)

		        if (teleportAuthoring == 0)
                    goto INSN_18246AE2D
                endif
		    endif
            
		    local1[1] = teleportAuthoring
		    ProjectM.Behaviours.LookAlongRotationAuthoring lookAlongRotationAuthoring = new ProjectM.Behaviours.LookAlongRotationAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    lookAlongRotationAuthoring..ctor(behaviourTreeNodeAuthoringArray2) //(BehaviourTreeNodeAuthoring[] children)
		    lookAlongRotationAuthoring.Register = "InteractPointRotation"
		    lookAlongRotationAuthoring.SucceedOnCompletion = True

		    if (behaviourTreeNodeAuthoringArray2 == 0)
                goto INSN_18246AE4D
            endif
		    local1[2] = lookAlongRotationAuthoring
		    System.Single minDestinationWaitTime = this.MinDestinationWaitTime
		    System.Single maxDestinationWaitTime = this.MaxDestinationWaitTime
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(minDestinationWaitTime, maxDestinationWaitTime) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_18246AD52
            endif

		    if (delayAuthoring == 0)
                goto INSN_18246AE6D
            endif

		    INSN_18246AD52:
		    local1[3] = delayAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray3 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor(0x1000, behaviourTreeNodeAuthoringArray3) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_18246ADB9
            endif

		    if (transitionAuthoring == 0)
                goto INSN_18246AE8D
            endif

		    INSN_18246ADB9:
		    local1[4] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring
		    throw new System.NullReferenceException()
		endif
        

		INSN_18246AE2D:

		INSN_18246AE4D:

		INSN_18246AE6D:

		INSN_18246AE8D:



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantBehaviourComponent
	System.Void .ctor()

		base..ctor()
		return


