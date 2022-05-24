Type: MinerBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.MinerBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(behaviourTreeNodeAuthoringArray) //(BehaviourTreeNodeAuthoring[] children)
		isInStateInstantAuthoring.State = 2

		if (isInStateInstantAuthoring != 0)
		    local1[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		    ProjectM.Behaviours.Bool_IsTrueInstantAuthoring bool_IsTrueInstantAuthoring = new ProjectM.Behaviours.Bool_IsTrueInstantAuthoring()

		    bool_IsTrueInstantAuthoring..ctor("HasBeenIdle") //(String register)

		    if (bool_IsTrueInstantAuthoring != 0)

		        if (bool_IsTrueInstantAuthoring == 0)
                    goto INSN_180CF2F38
                endif
		    endif
            
		    local6[0] = bool_IsTrueInstantAuthoring
		    ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		    clearAggroAuthoring..ctor()

		    if (clearAggroAuthoring == 0)
                goto INSN_180CF20E0
            endif

		    if (clearAggroAuthoring == 0)
                goto INSN_180CF2F58
            endif

		    INSN_180CF20E0:
		    local6[1] = clearAggroAuthoring
		    ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray2 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    killAllMinionsAuthoring..ctor(behaviourTreeNodeAuthoringArray2) //(BehaviourTreeNodeAuthoring[] children)

		    if (killAllMinionsAuthoring == 0)
                goto INSN_180CF215B
            endif

		    if (behaviourTreeNodeAuthoringArray2 == 0)
                goto INSN_180CF2F78
            endif

		    INSN_180CF215B:
		    local6[2] = killAllMinionsAuthoring
		    ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray3 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    resetAllCooldownsAuthoring..ctor(behaviourTreeNodeAuthoringArray3) //(BehaviourTreeNodeAuthoring[] children)

		    if (resetAllCooldownsAuthoring == 0)
                goto INSN_180CF21D6
            endif

		    if (behaviourTreeNodeAuthoringArray3 == 0)
                goto INSN_180CF2F98
            endif

		    INSN_180CF21D6:
		    local6[3] = resetAllCooldownsAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_180CF2232
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_180CF2FB8
            endif

		    INSN_180CF2232:
		    local5[0] = sequenceAuthoring
		    ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		    succeederAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)

		    if (succeederAuthoring == 0)
                goto INSN_180CF2286
            endif

		    if (succeederAuthoring == 0)
                goto INSN_180CF2FD8
            endif

		    INSN_180CF2286:
		    local1[1] = succeederAuthoring
		    ProjectM.Behaviours.Bool_SetAuthoring bool_SetAuthoring = new ProjectM.Behaviours.Bool_SetAuthoring()

		    bool_SetAuthoring..ctor(True, "HasBeenIdle") //(Boolean value, String register)

		    if (bool_SetAuthoring == 0)
                goto INSN_180CF22DF
            endif

		    if (bool_SetAuthoring == 0)
                goto INSN_180CF2FF8
            endif

		    INSN_180CF22DF:
		    local1[2] = bool_SetAuthoring
		    ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray4 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    setMoveSpeedAuthoring..ctor(behaviourTreeNodeAuthoringArray4) //(BehaviourTreeNodeAuthoring[] children)
		    ulong local26 = 0
		    setMoveSpeedAuthoring.Speed = local26

		    if (behaviourTreeNodeAuthoringArray4 == 0)
                goto INSN_180CF3018
            endif
		    local1[3] = setMoveSpeedAuthoring
		    System.Int32 4 = 4
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local27 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[0]
		    System.Int32 2 = 2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[0]
		    ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray5 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    hasAggroTargetMonitorAuthoring..ctor(behaviourTreeNodeAuthoringArray5) //(BehaviourTreeNodeAuthoring[] children)
		    hasAggroTargetMonitorAuthoring.Invert = True

		    if (behaviourTreeNodeAuthoringArray5 == 0)
                goto INSN_180CF3038
            endif
		    local28[0] = hasAggroTargetMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local32 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		    currentPositionToBlackboardAuthoring..ctor("IdleDisruptedPos") //(String register)

		    if (currentPositionToBlackboardAuthoring == 0)
                goto INSN_180CF2479
            endif

		    if (currentPositionToBlackboardAuthoring == 0)
                goto INSN_180CF3058
            endif

		    INSN_180CF2479:
		    local32[0] = currentPositionToBlackboardAuthoring

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray6 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring..ctor(8, behaviourTreeNodeAuthoringArray6) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring == 0)
                goto INSN_180CF24DF
            endif

		    if (transitionAuthoring == 0)
                goto INSN_180CF3078
            endif

		    INSN_180CF24DF:
		    local32[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local32) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_180CF2533
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_180CF3098
            endif

		    INSN_180CF2533:
		    local28[1] = sequenceAuthoring2
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_180CF258F
            endif

		    if (selectorAuthoring == 0)
                goto INSN_180CF30B8
            endif

		    INSN_180CF258F:
		    local27[0] = selectorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local42 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray7 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    hasAlertTargetMonitorAuthoring..ctor(behaviourTreeNodeAuthoringArray7) //(BehaviourTreeNodeAuthoring[] children)
		    hasAlertTargetMonitorAuthoring.Invert = True

		    if (behaviourTreeNodeAuthoringArray7 == 0)
                goto INSN_180CF30D8
            endif
		    local42[0] = hasAlertTargetMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local46 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		    currentPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		    if (currentPositionToBlackboardAuthoring2 == 0)
                goto INSN_180CF269A
            endif

		    if (currentPositionToBlackboardAuthoring2 == 0)
                goto INSN_180CF30F8
            endif

		    INSN_180CF269A:
		    local46[0] = currentPositionToBlackboardAuthoring2

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray8 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 4 = 4

		    transitionAuthoring2..ctor(4, behaviourTreeNodeAuthoringArray8) //(GenericEnemyState newState, BehaviourTreeNodeAuthoring[] children)

		    if (transitionAuthoring2 == 0)
                goto INSN_180CF2700
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_180CF3118
            endif

		    INSN_180CF2700:
		    local46[1] = transitionAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local46) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring3 == 0)
                goto INSN_180CF2754
            endif

		    if (sequenceAuthoring3 == 0)
                goto INSN_180CF3138
            endif

		    INSN_180CF2754:
		    local42[1] = sequenceAuthoring3
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring2..ctor(local42) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring2 == 0)
                goto INSN_180CF27A7
            endif

		    if (selectorAuthoring2 == 0)
                goto INSN_180CF3158
            endif

		    INSN_180CF27A7:
		    local27[1] = selectorAuthoring2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local56 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local57 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    System.Single resourceNodeRange = this.ResourceNodeRange
		    ProjectM.Behaviours.TrySetEntityToClosestResourceNodeAuthoring trySetEntityToClosestResourceNodeAuthoring = new ProjectM.Behaviours.TrySetEntityToClosestResourceNodeAuthoring()

		    trySetEntityToClosestResourceNodeAuthoring..ctor(resourceNodeRange, "TargetEntity") //(Single range, String register)

		    if (trySetEntityToClosestResourceNodeAuthoring == 0)
                goto INSN_180CF283F
            endif

		    if (trySetEntityToClosestResourceNodeAuthoring == 0)
                goto INSN_180CF3178
            endif

		    INSN_180CF283F:
		    local57[0] = trySetEntityToClosestResourceNodeAuthoring
		    System.Single resourceNodeDistance = this.ResourceNodeDistance
		    ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring trySetPosToValidPosAroundEntityAuthoring = new ProjectM.Behaviours.TrySetPosToValidPosAroundEntityAuthoring()
		    resourceNodeRange = resourceNodeDistance

		    trySetPosToValidPosAroundEntityAuthoring..ctor(resourceNodeRange, "TargetEntity", "TargetPos") //(Single range, String entityRegister, String posRegister)

		    if (trySetPosToValidPosAroundEntityAuthoring == 0)
                goto INSN_180CF28A9
            endif

		    if (trySetPosToValidPosAroundEntityAuthoring == 0)
                goto INSN_180CF3198
            endif

		    INSN_180CF28A9:
		    local57[1] = trySetPosToValidPosAroundEntityAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local63 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring isBlackboardEntityNullMonitorAuthoring = new ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray9 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    isBlackboardEntityNullMonitorAuthoring..ctor(behaviourTreeNodeAuthoringArray9) //(BehaviourTreeNodeAuthoring[] children)
		    isBlackboardEntityNullMonitorAuthoring.InRegister = "TargetEntity"
		    isBlackboardEntityNullMonitorAuthoring.Invert = True

		    if (behaviourTreeNodeAuthoringArray9 == 0)
                goto INSN_180CF31B8
            endif
		    local63[0] = isBlackboardEntityNullMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local67 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local68 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local69 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ulong local70 = 0

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition()

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_180CF29DD
            endif

		    if (behaviourTreeNodeAuthoring == 0)
                goto INSN_180CF31D8
            endif

		    INSN_180CF29DD:
		    local69[0] = behaviourTreeNodeAuthoring
		    ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		    teleportAuthoring..ctor("TargetPos") //(String positionRegister)

		    if (teleportAuthoring == 0)
                goto INSN_180CF2A34
            endif

		    if (teleportAuthoring == 0)
                goto INSN_180CF31F8
            endif

		    INSN_180CF2A34:
		    local69[1] = teleportAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring3..ctor(local69) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring3 == 0)
                goto INSN_180CF2A90
            endif

		    if (selectorAuthoring3 == 0)
                goto INSN_180CF3218
            endif

		    INSN_180CF2A90:
		    local68[0] = selectorAuthoring3
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local76 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitorAuthoring positionInPathfindingLineOfSightMonitorAuthoring = new ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitorAuthoring()

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] behaviourTreeNodeAuthoringArray10 = System.Array.Empty<ProjectM.Behaviours.BehaviourTreeNodeAuthoring>()

		    positionInPathfindingLineOfSightMonitorAuthoring..ctor(behaviourTreeNodeAuthoringArray10) //(BehaviourTreeNodeAuthoring[] children)
		    positionInPathfindingLineOfSightMonitorAuthoring.IgnoreSize = False
		    positionInPathfindingLineOfSightMonitorAuthoring.PositionRegister = local78
		    positionInPathfindingLineOfSightMonitorAuthoring.Invert = True

		    if (local78 == 0)
                goto INSN_180CF3238
            endif
		    local76[0] = positionInPathfindingLineOfSightMonitorAuthoring
		    ProjectM.Behaviours.SucceederAuthoring succeederAuthoring2 = new ProjectM.Behaviours.SucceederAuthoring()

		    succeederAuthoring2..ctor(local76) //(BehaviourTreeNodeAuthoring[] children)

		    if (succeederAuthoring2 == 0)
                goto INSN_180CF2BA9
            endif

		    if (succeederAuthoring2 == 0)
                goto INSN_180CF3258
            endif

		    INSN_180CF2BA9:
		    local68[1] = succeederAuthoring2
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring..ctor(local68) //(BehaviourTreeNodeAuthoring[] children)
		    ulong local85 = 0
		    parallelAuthoring.FailPolicy = 2
		    parallelAuthoring.SuccessPolicy = local85

		    if (parallelAuthoring == 0)
                goto INSN_180CF3278
            endif
		    local67[0] = parallelAuthoring
		    ProjectM.Behaviours.ApproachEntityAuthoring approachEntityAuthoring = new ProjectM.Behaviours.ApproachEntityAuthoring()
		    resourceNodeRange = resourceNodeDistance
		    ulong local87 = 0

		    approachEntityAuthoring..ctor(resourceNodeRange, resourceNodeDistance, "TargetEntity", local87, local85) //(Single targetMinDistance, Single targetMaxDistance, String entityRegister, Single targetGoalDistance, Boolean succeedOnTargetReached)

		    if (approachEntityAuthoring == 0)
                goto INSN_180CF2C95
            endif

		    if (approachEntityAuthoring == 0)
                goto INSN_180CF3298
            endif

		    INSN_180CF2C95:
		    local67[1] = approachEntityAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring4..ctor(local67) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring4 == 0)
                goto INSN_180CF2CE9
            endif

		    if (sequenceAuthoring4 == 0)
                goto INSN_180CF32B8
            endif

		    INSN_180CF2CE9:
		    local63[1] = sequenceAuthoring4
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring2 = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring2..ctor(local63) //(BehaviourTreeNodeAuthoring[] children)
		    parallelAuthoring2.SuccessPolicy = 2

		    if (parallelAuthoring2 == 0)
                goto INSN_180CF32D8
            endif
		    local57[2] = parallelAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring5..ctor(local57) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring5 == 0)
                goto INSN_180CF2DA4
            endif

		    if (sequenceAuthoring5 == 0)
                goto INSN_180CF32F8
            endif

		    INSN_180CF2DA4:
		    local56[0] = sequenceAuthoring5
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()

		    repeaterAuthoring..ctor(local56) //(BehaviourTreeNodeAuthoring[] children)
		    repeaterAuthoring.Policy = 2

		    if (repeaterAuthoring == 0)
                goto INSN_180CF3318
            endif
		    local27[2] = repeaterAuthoring
		    ulong local96 = 0
		    ulong local97 = 0

		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.RegenerateHealth(local87, resourceNodeRange, local97, local96) //(Single regenerateHealthFrequency, Single regenerateHealthPercentage, Int32 regenerateHealthAbsoluteValue, Boolean useAbsoluteRegenerateHealthValue)

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_180CF2E56
            endif

		    if (behaviourTreeNodeAuthoring2 == 0)
                goto INSN_180CF3338
            endif

		    INSN_180CF2E56:
		    local27[3] = behaviourTreeNodeAuthoring2
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring3 = new ProjectM.Behaviours.ParallelAuthoring()

		    parallelAuthoring3..ctor(local27) //(BehaviourTreeNodeAuthoring[] children)
		    parallelAuthoring3.SuccessPolicy = 1
		    parallelAuthoring3.FailPolicy = 2

		    if (parallelAuthoring3 == 0)
                goto INSN_180CF3358
            endif
		    local1[4] = parallelAuthoring3
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring6..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		    return sequenceAuthoring6
		    throw new System.NullReferenceException()
		endif
        

		INSN_180CF2F38:

		INSN_180CF2F58:

		INSN_180CF2F78:

		INSN_180CF2F98:

		INSN_180CF2FB8:

		INSN_180CF2FD8:

		INSN_180CF2FF8:

		INSN_180CF3018:

		INSN_180CF3038:

		INSN_180CF3058:

		INSN_180CF3078:

		INSN_180CF3098:

		INSN_180CF30B8:

		INSN_180CF30D8:

		INSN_180CF30F8:

		INSN_180CF3118:

		INSN_180CF3138:

		INSN_180CF3158:

		INSN_180CF3178:

		INSN_180CF3198:

		INSN_180CF31B8:

		INSN_180CF31D8:

		INSN_180CF31F8:

		INSN_180CF3218:

		INSN_180CF3238:

		INSN_180CF3258:

		INSN_180CF3278:

		INSN_180CF3298:

		INSN_180CF32B8:

		INSN_180CF32D8:

		INSN_180CF32F8:

		INSN_180CF3318:

		INSN_180CF3338:

		INSN_180CF3358:



	Generated Pseudocode:

	Declaring Type: ProjectM.MinerBehaviourComponent
	System.Void .ctor()

		base..ctor()
		return


