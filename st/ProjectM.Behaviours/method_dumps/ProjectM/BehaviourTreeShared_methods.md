Type: BehaviourTreeShared


	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericIdleBehaviour(System.Single minIdleChillTime, System.Single maxIdleChillTime, System.Single maxWanderDistanceFromHome, System.Single regenerateHealthFrequency, System.Single regenerateHealthPercentage)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local5) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB6BFF
            endif
		endif
        
		local5[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.Bool_IsTrueInstantAuthoring bool_IsTrueInstantAuthoring = new ProjectM.Behaviours.Bool_IsTrueInstantAuthoring()

		bool_IsTrueInstantAuthoring..ctor("HasBeenIdle") //(String register)

		if (bool_IsTrueInstantAuthoring == 0)
            goto INSN_180EB60FA
        endif

		if (bool_IsTrueInstantAuthoring == 0)
            goto INSN_180EB6C1F
        endif

		INSN_180EB60FA:
		local9[0] = bool_IsTrueInstantAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_180EB6149
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_180EB6C3F
        endif

		INSN_180EB6149:
		local9[1] = clearAggroAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_180EB6198
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_180EB6C5F
        endif

		INSN_180EB6198:
		local9[2] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_180EB61E7
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_180EB6C7F
        endif

		INSN_180EB61E7:
		local9[3] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB6243
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB6C9F
        endif

		INSN_180EB6243:
		local8[0] = sequenceAuthoring
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local8) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_180EB6297
        endif

		if (succeederAuthoring == 0)
            goto INSN_180EB6CBF
        endif

		INSN_180EB6297:
		local5[1] = succeederAuthoring
		ProjectM.Behaviours.Bool_SetAuthoring bool_SetAuthoring = new ProjectM.Behaviours.Bool_SetAuthoring()

		bool_SetAuthoring..ctor(True, "HasBeenIdle") //(Boolean value, String register)

		if (bool_SetAuthoring == 0)
            goto INSN_180EB62F0
        endif

		if (bool_SetAuthoring == 0)
            goto INSN_180EB6CDF
        endif

		INSN_180EB62F0:
		local5[2] = bool_SetAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local26 = 0

		setMoveSpeedAuthoring..ctor(local26) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180EB6342
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180EB6CFF
        endif

		INSN_180EB6342:
		local5[3] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local27 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180EB63C5
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180EB6D1F
        endif

		INSN_180EB63C5:
		local28[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local31 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB643A
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB6D3F
        endif

		INSN_180EB643A:
		local31[0] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB64A1
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB6D5F
        endif

		INSN_180EB64A1:
		local31[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local31) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB64F5
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB6D7F
        endif

		INSN_180EB64F5:
		local28[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180EB6552
        endif

		if (selectorAuthoring == 0)
            goto INSN_180EB6D9F
        endif

		INSN_180EB6552:
		local27[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_180EB65C1
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_180EB6DBF
        endif

		INSN_180EB65C1:
		local40[0] = hasAlertTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB6636
        endif

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB6DDF
        endif

		INSN_180EB6636:
		local43[0] = currentPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 4 = 4

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180EB669D
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_180EB6DFF
        endif

		INSN_180EB669D:
		local43[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB66F1
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB6E1F
        endif

		INSN_180EB66F1:
		local40[1] = sequenceAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local40) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_180EB6745
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_180EB6E3F
        endif

		INSN_180EB6745:
		local27[1] = selectorAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local52 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local53 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.ShouldWanderWhenIdleInstantAuthoring shouldWanderWhenIdleInstantAuthoring = new ProjectM.Behaviours.ShouldWanderWhenIdleInstantAuthoring()

		shouldWanderWhenIdleInstantAuthoring..ctor()

		if (shouldWanderWhenIdleInstantAuthoring == 0)
            goto INSN_180EB67C5
        endif

		if (shouldWanderWhenIdleInstantAuthoring == 0)
            goto INSN_180EB6E5F
        endif

		INSN_180EB67C5:
		local53[0] = shouldWanderWhenIdleInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local56 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local57 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()
		maxWanderDistanceFromHome = maxIdleChillTime
		maxIdleChillTime = minIdleChillTime

		delayAuthoring..ctor(maxIdleChillTime, maxWanderDistanceFromHome) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_180EB684E
        endif

		if (delayAuthoring == 0)
            goto INSN_180EB6E7F
        endif

		INSN_180EB684E:
		local57[0] = delayAuthoring
		ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring setPosToRandomTileAroundBlackboardPosAuthoring = new ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring()
		maxIdleChillTime = maxWanderDistanceFromHome

		setPosToRandomTileAroundBlackboardPosAuthoring..ctor(maxIdleChillTime, maxWanderDistanceFromHome, "HomePos", local62) //(Single minRadius, Single maxRadius, String inRegister, String outRegister)

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_180EB68BD
        endif

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_180EB6E9F
        endif

		INSN_180EB68BD:
		local57[1] = setPosToRandomTileAroundBlackboardPosAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(10, 500) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB690B
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB6EBF
        endif

		INSN_180EB690B:
		local57[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local57) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB6968
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB6EDF
        endif

		INSN_180EB6968:
		local56[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local56) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EB69C2
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EB6EFF
        endif

		INSN_180EB69C2:
		local53[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local53) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB6A1F
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB6F1F
        endif

		INSN_180EB6A1F:
		local52[0] = sequenceAuthoring5
		ProjectM.Behaviours.LookAlongSpawnRotationAuthoring lookAlongSpawnRotationAuthoring = new ProjectM.Behaviours.LookAlongSpawnRotationAuthoring()

		lookAlongSpawnRotationAuthoring..ctor(True) //(Boolean succeedOnCompletion)

		if (lookAlongSpawnRotationAuthoring == 0)
            goto INSN_180EB6A72
        endif

		if (lookAlongSpawnRotationAuthoring == 0)
            goto INSN_180EB6F3F
        endif

		INSN_180EB6A72:
		local52[1] = lookAlongSpawnRotationAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring3..ctor(local52) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring3 == 0)
            goto INSN_180EB6AC6
        endif

		if (selectorAuthoring3 == 0)
            goto INSN_180EB6F5F
        endif

		INSN_180EB6AC6:
		local27[2] = selectorAuthoring3
		ulong local76 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.RegenerateHealth()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB6B20
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB6F7F
        endif

		INSN_180EB6B20:
		local27[3] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(1, local76, local27) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EB6B82
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EB6F9F
        endif

		INSN_180EB6B82:
		local5[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring6
		throw new System.NullReferenceException()

		INSN_180EB6BFF:

		INSN_180EB6C1F:

		INSN_180EB6C3F:

		INSN_180EB6C5F:

		INSN_180EB6C7F:

		INSN_180EB6C9F:

		INSN_180EB6CBF:

		INSN_180EB6CDF:

		INSN_180EB6CFF:

		INSN_180EB6D1F:

		INSN_180EB6D3F:

		INSN_180EB6D5F:

		INSN_180EB6D7F:

		INSN_180EB6D9F:

		INSN_180EB6DBF:

		INSN_180EB6DDF:

		INSN_180EB6DFF:

		INSN_180EB6E1F:

		INSN_180EB6E3F:

		INSN_180EB6E5F:

		INSN_180EB6E7F:

		INSN_180EB6E9F:

		INSN_180EB6EBF:

		INSN_180EB6EDF:

		INSN_180EB6EFF:

		INSN_180EB6F1F:

		INSN_180EB6F3F:

		INSN_180EB6F5F:

		INSN_180EB6F7F:

		INSN_180EB6F9F:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericAlertBehaviour()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 4 = 4

		isInStateInstantAuthoring..ctor(4, local0) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB0466
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180EAFEDE
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_180EB0486
        endif

		INSN_180EAFEDE:
		local4[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EAFF44
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB04A6
        endif

		INSN_180EAFF44:
		local4[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180EAFFA0
        endif

		if (selectorAuthoring == 0)
            goto INSN_180EB04C6
        endif

		INSN_180EAFFA0:
		local3[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring trySetEntityToPrimaryAlertTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring()

		trySetEntityToPrimaryAlertTargetAuthoring..ctor("TargetEntity") //(String register)

		if (trySetEntityToPrimaryAlertTargetAuthoring == 0)
            goto INSN_180EB0028
        endif

		if (trySetEntityToPrimaryAlertTargetAuthoring == 0)
            goto INSN_180EB04E6
        endif

		INSN_180EB0028:
		local12[0] = trySetEntityToPrimaryAlertTargetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180EB008E
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_180EB0506
        endif

		INSN_180EB008E:
		local12[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_180EB00EA
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_180EB0526
        endif

		INSN_180EB00EA:
		local11[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local11) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EB0142
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EB0546
        endif

		INSN_180EB0142:
		local3[1] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring entityInPathfindingLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring()

		entityInPathfindingLineOfSightInstantAuthoring..ctor(True, "TargetEntity") //(Boolean ignoreSize, String entityRegister)

		if (entityInPathfindingLineOfSightInstantAuthoring == 0)
            goto INSN_180EB01E0
        endif

		if (entityInPathfindingLineOfSightInstantAuthoring == 0)
            goto INSN_180EB0566
        endif

		INSN_180EB01E0:
		local23[0] = entityInPathfindingLineOfSightInstantAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB023E
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB0586
        endif

		INSN_180EB023E:
		local23[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB029A
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB05A6
        endif

		INSN_180EB029A:
		local22[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local22) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB02FB
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB05C6
        endif

		INSN_180EB02FB:
		local21[0] = repeaterAuthoring2
		ProjectM.Behaviours.LookAtPositionAuthoring lookAtPositionAuthoring = new ProjectM.Behaviours.LookAtPositionAuthoring()
		ulong local34 = 0

		lookAtPositionAuthoring..ctor(local34, "TargetPos") //(Boolean succeedOnCompletion, String register)

		if (lookAtPositionAuthoring == 0)
            goto INSN_180EB0354
        endif

		if (lookAtPositionAuthoring == 0)
            goto INSN_180EB05E6
        endif

		INSN_180EB0354:
		local21[1] = lookAtPositionAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local37, 2, local21) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EB03B1
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EB0606
        endif

		INSN_180EB03B1:
		local3[2] = parallelAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring2 = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring2..ctor(2, 2, local3) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring2 == 0)
            goto INSN_180EB040E
        endif

		if (parallelAuthoring2 == 0)
            goto INSN_180EB0626
        endif

		INSN_180EB040E:
		local0[1] = parallelAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_180EB0466:

		INSN_180EB0486:

		INSN_180EB04A6:

		INSN_180EB04C6:

		INSN_180EB04E6:

		INSN_180EB0506:

		INSN_180EB0526:

		INSN_180EB0546:

		INSN_180EB0566:

		INSN_180EB0586:

		INSN_180EB05A6:

		INSN_180EB05C6:

		INSN_180EB05E6:

		INSN_180EB0606:

		INSN_180EB0626:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericCombatBehaviour(System.Boolean alertAllies, System.Boolean wallhack, System.Single leaveDelay_noAggro, ProjectM.RelocationSettingsAsset relocationSettings)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring entityInPathfindingLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring()
		ulong local10 = 0

		entityInPathfindingLineOfSightInstantAuthoring..ctor(local10, "TargetEntity") //(Boolean ignoreSize, String entityRegister)

		if (entityInPathfindingLineOfSightInstantAuthoring != 0)

		    if (entityInPathfindingLineOfSightInstantAuthoring == 0)
                goto INSN_180EB0DA6
            endif
		endif
        
		local7[0] = entityInPathfindingLineOfSightInstantAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB084A
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB0DC6
        endif

		INSN_180EB084A:
		local7[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB08A6
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB0DE6
        endif

		INSN_180EB08A6:
		local6[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring..ctor(1, local6) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EB0907
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EB0E06
        endif

		INSN_180EB0907:
		local5[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		System.Single combatAreaRelocationDistance = relocationSettings.CombatAreaRelocationDistance
		ProjectM.Behaviours.GenericCombatMovementAuthoring genericCombatMovementAuthoring = new ProjectM.Behaviours.GenericCombatMovementAuthoring()

		genericCombatMovementAuthoring..ctor(combatAreaRelocationDistance, 1, "TargetEntity", local23) //(Single combatAreaRelocateDistance, Single collisionChangeDirectionCooldown, String entityRegister, String exitReasonRegister)

		if (genericCombatMovementAuthoring == 0)
            goto INSN_180EB09CC
        endif

		if (genericCombatMovementAuthoring == 0)
            goto INSN_180EB0E26
        endif

		INSN_180EB09CC:
		local18[0] = genericCombatMovementAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()
		ulong local27 = 0

		isBusyMonitorAuthoring..ctor(local27) //(Boolean invert)

		if (isBusyMonitorAuthoring == 0)
            goto INSN_180EB0A3B
        endif

		if (isBusyMonitorAuthoring == 0)
            goto INSN_180EB0E46
        endif

		INSN_180EB0A3B:
		local24[0] = isBusyMonitorAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_180EB0A8E
        endif

		if (inverterAuthoring == 0)
            goto INSN_180EB0E66
        endif

		INSN_180EB0A8E:
		local18[1] = inverterAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB0AF5
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB0E86
        endif

		INSN_180EB0AF5:
		local18[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB0B51
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB0EA6
        endif

		INSN_180EB0B51:
		local17[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring2..ctor(1, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB0BA9
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB0EC6
        endif

		INSN_180EB0BA9:
		local5[1] = repeaterAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local37 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(1, local37, local5) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EB0C12
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EB0EE6
        endif

		INSN_180EB0C12:
		local4[0] = parallelAuthoring
		combatAreaRelocationDistance = leaveDelay_noAggro

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.NoLineOfSightCombat(wallhack, combatAreaRelocationDistance) //(Boolean wallhack, Single noAggroReturnDelay)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB0C5B
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB0F06
        endif

		INSN_180EB0C5B:
		local4[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local43) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_180EB0CFC
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_180EB0F26
        endif

		INSN_180EB0CFC:
		local43[0] = isInStateInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.Combat(alertAllies, selectorAuthoring) //(Boolean alertAllies, BehaviourTreeNodeAuthoring combatLoop)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB0D44
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB0F46
        endif

		INSN_180EB0D44:
		local43[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_180EB0DA6:

		INSN_180EB0DC6:

		INSN_180EB0DE6:

		INSN_180EB0E06:

		INSN_180EB0E26:

		INSN_180EB0E46:

		INSN_180EB0E66:

		INSN_180EB0E86:

		INSN_180EB0EA6:

		INSN_180EB0EC6:

		INSN_180EB0EE6:

		INSN_180EB0F06:

		INSN_180EB0F26:

		INSN_180EB0F46:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericCombatRelocateBehaviour(ProjectM.RelocationSettingsAsset relocationSettings, System.Boolean alertAllies)

		[instruction error - managed method being called is null]

		if (relocationSettings == 0)

		    if (relocationSettings == 0)
		    else
		    endif
            

		    if (1 != 0)
                goto INSN_180EB119A
            endif
		    ulong local8 = 0

		    UnityEngine.Vector2 one = UnityEngine.Vector2.one
		    System.Single local10 = one * 3.4028235E+38
		    System.Single local11 =  * 3.4028235E+38
		    relocationSettings.TimeMinMax = local10
		    relocationSettings.TimeMinMax.y = local11
		endif
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local13 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.Int_EqualsInstantAuthoring int_EqualsInstantAuthoring = new ProjectM.Behaviours.Int_EqualsInstantAuthoring()
		ulong local17 = 0

		int_EqualsInstantAuthoring..ctor("GenericCombatMovementExitReason", local17) //(String register, Int32 value)

		if (int_EqualsInstantAuthoring == 0)
            goto INSN_180EB1220
        endif

		if (int_EqualsInstantAuthoring == 0)
            goto INSN_180EB210F
        endif

		INSN_180EB1220:
		local14[0] = int_EqualsInstantAuthoring
		ProjectM.Behaviours.Relocate_Stuck_FindPosAuthoring relocate_Stuck_FindPosAuthoring = new ProjectM.Behaviours.Relocate_Stuck_FindPosAuthoring()

		relocate_Stuck_FindPosAuthoring..ctor("TargetEntity", "TargetPos") //(String targetEntityRegister, String outRegister)

		if (relocate_Stuck_FindPosAuthoring == 0)
            goto INSN_180EB127E
        endif

		if (relocate_Stuck_FindPosAuthoring == 0)
            goto INSN_180EB212F
        endif

		INSN_180EB127E:
		local14[1] = relocate_Stuck_FindPosAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()
		ulong local21 = 0
		System.Int32 -1 = 4294967295

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_180EB12E5
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_180EB214F
        endif

		INSN_180EB12E5:
		local14[2] = findPathToPositionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB1341
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB216F
        endif

		INSN_180EB1341:
		local13[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		System.Single combatAreaRelocationDistance = relocationSettings.CombatAreaRelocationDistance
		ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring relocate_CombatArea_FindPosAuthoring = new ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring()

		relocate_CombatArea_FindPosAuthoring..ctor(combatAreaRelocationDistance, 45, "IdleDisruptedPos", local29, local28) //(Single combatAreaDistance, Single minAngle, String homePosRegister, String targetEntityRegister, String outRegister)

		if (relocate_CombatArea_FindPosAuthoring == 0)
            goto INSN_180EB13E7
        endif

		if (relocate_CombatArea_FindPosAuthoring == 0)
            goto INSN_180EB218F
        endif

		INSN_180EB13E7:
		local24[0] = relocate_CombatArea_FindPosAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EB144D
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EB21AF
        endif

		INSN_180EB144D:
		local24[1] = findPathToPositionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB14A0
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB21CF
        endif

		INSN_180EB14A0:
		local13[1] = sequenceAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local33 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_180EB151B
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_180EB21EF
        endif

		INSN_180EB151B:
		local33[0] = copyFloat3Authoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring3 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring3..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring3 == 0)
            goto INSN_180EB1581
        endif

		if (findPathToPositionAuthoring3 == 0)
            goto INSN_180EB220F
        endif

		INSN_180EB1581:
		local33[1] = findPathToPositionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local33) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB15D4
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB222F
        endif

		INSN_180EB15D4:
		local13[2] = sequenceAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local39 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_180EB1648
        endif

		if (teleportAuthoring == 0)
            goto INSN_180EB224F
        endif

		INSN_180EB1648:
		local39[0] = teleportAuthoring
		ProjectM.Behaviours.FailerAuthoring failerAuthoring = new ProjectM.Behaviours.FailerAuthoring()

		failerAuthoring..ctor(local39) //(BehaviourTreeNodeAuthoring[] children)

		if (failerAuthoring == 0)
            goto INSN_180EB169B
        endif

		if (failerAuthoring == 0)
            goto INSN_180EB226F
        endif

		INSN_180EB169B:
		local13[3] = failerAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local13) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180EB16F8
        endif

		if (selectorAuthoring == 0)
            goto INSN_180EB228F
        endif

		INSN_180EB16F8:
		local12[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local46 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180EB176E
        endif

		if (followPathAuthoring == 0)
            goto INSN_180EB22AF
        endif

		INSN_180EB176E:
		local46[0] = followPathAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()

		if (delayAuthoring == 0)
            goto INSN_180EB17CE
        endif

		if (delayAuthoring == 0)
            goto INSN_180EB22CF
        endif

		INSN_180EB17CE:
		local46[1] = delayAuthoring
		ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring relocate_ShouldEarlyOutAuthoring = new ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring()

		relocate_ShouldEarlyOutAuthoring..ctor()

		if (relocate_ShouldEarlyOutAuthoring == 0)
            goto INSN_180EB1837
        endif

		if (relocate_ShouldEarlyOutAuthoring == 0)
            goto INSN_180EB22EF
        endif

		INSN_180EB1837:
		local46[2] = relocate_ShouldEarlyOutAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local55 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Int_EqualsInstantAuthoring int_EqualsInstantAuthoring2 = new ProjectM.Behaviours.Int_EqualsInstantAuthoring()
		System.Int32 1 = 1

		int_EqualsInstantAuthoring2..ctor("GenericCombatMovementExitReason", 1) //(String register, Int32 value)

		if (int_EqualsInstantAuthoring2 == 0)
            goto INSN_180EB18AF
        endif

		if (int_EqualsInstantAuthoring2 == 0)
            goto INSN_180EB230F
        endif

		INSN_180EB18AF:
		local55[0] = int_EqualsInstantAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local58 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local59 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.RelocationData_CombatArea combatAreaData = relocationSettings.CombatAreaData
		System.Single single = combatAreaData.RecalculationFrequencyMinMax.y
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()

		if (delayAuthoring2 == 0)
            goto INSN_180EB194E
        endif

		if (delayAuthoring2 == 0)
            goto INSN_180EB232F
        endif

		INSN_180EB194E:
		local59[0] = delayAuthoring2
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB19AC
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB234F
        endif

		INSN_180EB19AC:
		local59[1] = entityPositionToBlackboardAuthoring

		System.Single combatAreaRelocationDistance2 = relocationSettings.CombatAreaRelocationDistance
		single = combatAreaRelocationDistance2
		ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring relocate_CombatArea_FindPosAuthoring2 = new ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring()

		relocate_CombatArea_FindPosAuthoring2..ctor(single, 45, "IdleDisruptedPos", local72, local71) //(Single combatAreaDistance, Single minAngle, String homePosRegister, String targetEntityRegister, String outRegister)

		if (relocate_CombatArea_FindPosAuthoring2 == 0)
            goto INSN_180EB1A39
        endif

		if (relocate_CombatArea_FindPosAuthoring2 == 0)
            goto INSN_180EB236F
        endif

		INSN_180EB1A39:
		local59[2] = relocate_CombatArea_FindPosAuthoring2
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring4 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring4..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring4 == 0)
            goto INSN_180EB1AA3
        endif

		if (findPathToPositionAuthoring4 == 0)
            goto INSN_180EB238F
        endif

		INSN_180EB1AA3:
		local59[3] = findPathToPositionAuthoring4
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_180EB1AFA
        endif

		if (pullPathAuthoring == 0)
            goto INSN_180EB23AF
        endif

		INSN_180EB1AFA:
		local59[4] = pullPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local59) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB1B56
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB23CF
        endif

		INSN_180EB1B56:
		local58[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local58) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EB1BAE
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EB23EF
        endif

		INSN_180EB1BAE:
		local55[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local55) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB1C02
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB240F
        endif

		INSN_180EB1C02:
		local46[3] = sequenceAuthoring5
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local83 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Int_EqualsInstantAuthoring int_EqualsInstantAuthoring3 = new ProjectM.Behaviours.Int_EqualsInstantAuthoring()
		ulong local86 = 0

		int_EqualsInstantAuthoring3..ctor("GenericCombatMovementExitReason", local86) //(String register, Int32 value)

		if (int_EqualsInstantAuthoring3 == 0)
            goto INSN_180EB1C79
        endif

		if (int_EqualsInstantAuthoring3 == 0)
            goto INSN_180EB242F
        endif

		INSN_180EB1C79:
		local83[0] = int_EqualsInstantAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local87 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local88 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		System.Single combatAreaRelocationDistance3 = relocationSettings.CombatAreaRelocationDistance
		single = combatAreaRelocationDistance3
		ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring shouldCombatAreaRelocateInstantAuthoring = new ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring()

		shouldCombatAreaRelocateInstantAuthoring..ctor(single) //(Single combatAreaRelocateDistance)

		if (shouldCombatAreaRelocateInstantAuthoring == 0)
            goto INSN_180EB1D0B
        endif

		if (shouldCombatAreaRelocateInstantAuthoring == 0)
            goto INSN_180EB244F
        endif

		INSN_180EB1D0B:
		local88[0] = shouldCombatAreaRelocateInstantAuthoring
		ProjectM.Behaviours.Int_SetAuthoring int_SetAuthoring = new ProjectM.Behaviours.Int_SetAuthoring()
		System.Int32 1 = 1

		int_SetAuthoring..ctor(1, "GenericCombatMovementExitReason") //(Int32 value, String register)

		if (int_SetAuthoring == 0)
            goto INSN_180EB1D66
        endif

		if (int_SetAuthoring == 0)
            goto INSN_180EB246F
        endif

		INSN_180EB1D66:
		local88[1] = int_SetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB1DCD
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB248F
        endif

		INSN_180EB1DCD:
		local88[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local88) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring6 == 0)
            goto INSN_180EB1E29
        endif

		if (sequenceAuthoring6 == 0)
            goto INSN_180EB24AF
        endif

		INSN_180EB1E29:
		local87[0] = sequenceAuthoring6
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local87) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB1E81
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB24CF
        endif

		INSN_180EB1E81:
		local83[1] = repeaterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring7..ctor(local83) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring7 == 0)
            goto INSN_180EB1ED5
        endif

		if (sequenceAuthoring7 == 0)
            goto INSN_180EB24EF
        endif

		INSN_180EB1ED5:
		local46[4] = sequenceAuthoring7
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local104 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(local104, 1, local46) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EB1F35
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EB250F
        endif

		INSN_180EB1F35:
		local12[1] = parallelAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180EB1F9F
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_180EB252F
        endif

		INSN_180EB1F9F:
		local12[2] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring8..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local110 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x40000, local110) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_180EB2043
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_180EB254F
        endif

		INSN_180EB2043:
		local110[0] = isInStateInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.Combat(alertAllies, sequenceAuthoring8) //(Boolean alertAllies, BehaviourTreeNodeAuthoring combatLoop)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB208B
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB256F
        endif

		INSN_180EB208B:
		local110[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring9 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring9..ctor(local110) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring9
		throw new System.IndexOutOfRangeException()

		INSN_180EB210F:

		INSN_180EB212F:

		INSN_180EB214F:

		INSN_180EB216F:

		INSN_180EB218F:

		INSN_180EB21AF:

		INSN_180EB21CF:

		INSN_180EB21EF:

		INSN_180EB220F:

		INSN_180EB222F:

		INSN_180EB224F:

		INSN_180EB226F:

		INSN_180EB228F:

		INSN_180EB22AF:

		INSN_180EB22CF:

		INSN_180EB22EF:

		INSN_180EB230F:

		INSN_180EB232F:

		INSN_180EB234F:

		INSN_180EB236F:

		INSN_180EB238F:

		INSN_180EB23AF:

		INSN_180EB23CF:

		INSN_180EB23EF:

		INSN_180EB240F:

		INSN_180EB242F:

		INSN_180EB244F:

		INSN_180EB246F:

		INSN_180EB248F:

		INSN_180EB24AF:

		INSN_180EB24CF:

		INSN_180EB24EF:

		INSN_180EB250F:

		INSN_180EB252F:

		INSN_180EB254F:

		INSN_180EB256F:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring Combat(System.Boolean alertAllies, ProjectM.Behaviours.BehaviourTreeNodeAuthoring combatLoop)

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.CreateAlertAlliesNode(alertAllies) //(Boolean alertAllies)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring != 0)

		    if (setMoveSpeedAuthoring == 0)
                goto INSN_180EAF9A5
            endif
		endif
        
		local4[0] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ulong local8 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.CheckInitialTransitionFromCombatConditions()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EAF80B
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EAF9C5
        endif

		INSN_180EAF80B:
		local7[0] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]

		if (combatLoop == 0)
            goto INSN_180EAF85E
        endif

		if (local10 == 0)
            goto INSN_180EAF9E5
        endif

		INSN_180EAF85E:
		local10[0] = combatLoop
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local10) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EAF8B6
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EAFA05
        endif

		INSN_180EAF8B6:
		local7[1] = repeaterAuthoring

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EAF8EC
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EAFA25
        endif

		INSN_180EAF8EC:
		local7[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor()

		if (parallelAuthoring == 0)
            goto INSN_180EAF94E
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EAFA45
        endif

		INSN_180EAF94E:
		local4[1] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EAF9A5:

		INSN_180EAF9C5:

		INSN_180EAF9E5:

		INSN_180EAFA05:

		INSN_180EAFA25:

		INSN_180EAFA45:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericReturnBehaviour()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 64 = 64

		isInStateInstantAuthoring..ctor(64, local0) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB7AF5
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 3 = 3

		setMoveSpeedAuthoring..ctor(3) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180EB7601
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_180EB7B15
        endif

		INSN_180EB7601:
		local0[1] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_180EB76B8
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_180EB7B35
        endif

		INSN_180EB76B8:
		local8[0] = copyFloat3Authoring
		System.Int32 -1 = 4294967295

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(5, -1) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB7706
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EB7B55
        endif

		INSN_180EB7706:
		local8[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local8) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB7763
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB7B75
        endif

		INSN_180EB7763:
		local7[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("TargetPos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_180EB77D7
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_180EB7B95
        endif

		INSN_180EB77D7:
		local15[0] = spawnPositionToBlackboardAuthoring
		System.Int32 -1 = 4294967295

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.PathToTargetPosition(5, -1) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB7825
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_180EB7BB5
        endif

		INSN_180EB7825:
		local15[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB7879
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB7BD5
        endif

		INSN_180EB7879:
		local7[1] = sequenceAuthoring2
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("IdleDisruptedPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_180EB78D0
        endif

		if (teleportAuthoring == 0)
            goto INSN_180EB7BF5
        endif

		INSN_180EB78D0:
		local7[2] = teleportAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_180EB792C
        endif

		if (selectorAuthoring == 0)
            goto INSN_180EB7C15
        endif

		INSN_180EB792C:
		local6[0] = selectorAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_180EB797B
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_180EB7C35
        endif

		INSN_180EB797B:
		local6[1] = clearAggroAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB79E1
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB7C55
        endif

		INSN_180EB79E1:
		local6[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB7A3D
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB7C75
        endif

		INSN_180EB7A3D:
		local5[0] = sequenceAuthoring3
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local5) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EB7A9F
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EB7C95
        endif

		INSN_180EB7A9F:
		local0[2] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring4
		throw new System.NullReferenceException()

		INSN_180EB7AF5:

		INSN_180EB7B15:

		INSN_180EB7B35:

		INSN_180EB7B55:

		INSN_180EB7B75:

		INSN_180EB7B95:

		INSN_180EB7BB5:

		INSN_180EB7BD5:

		INSN_180EB7BF5:

		INSN_180EB7C15:

		INSN_180EB7C35:

		INSN_180EB7C55:

		INSN_180EB7C75:

		INSN_180EB7C95:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericFollowBehaviour(System.Single regenerateHealthFrequency, System.Single regenerateHealthPercentage, System.Single pathRecalculationFrequency)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()
		ulong local6 = 0
		System.Int32 -1 = 4294967295

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EB519F
            endif
		endif
        
		local4[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_180EB28C5
        endif

		if (pullPathAuthoring == 0)
            goto INSN_180EB51BF
        endif

		INSN_180EB28C5:
		local4[1] = pullPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EB2921
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EB51DF
        endif

		INSN_180EB2921:
		local3[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_180EB2995
        endif

		if (teleportAuthoring == 0)
            goto INSN_180EB51FF
        endif

		INSN_180EB2995:
		local11[0] = teleportAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB29FC
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB521F
        endif

		INSN_180EB29FC:
		local11[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB2A4F
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_180EB523F
        endif

		INSN_180EB2A4F:
		local3[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local20 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EB2B19
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EB525F
        endif

		INSN_180EB2B19:
		local22[0] = findPathToPositionAuthoring2
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_180EB2B70
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_180EB527F
        endif

		INSN_180EB2B70:
		local22[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB2BCC
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_180EB529F
        endif

		INSN_180EB2BCC:
		local21[0] = sequenceAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.PatrolTeleportAuthoring patrolTeleportAuthoring = new ProjectM.Behaviours.PatrolTeleportAuthoring()

		patrolTeleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (patrolTeleportAuthoring == 0)
            goto INSN_180EB2C40
        endif

		if (patrolTeleportAuthoring == 0)
            goto INSN_180EB52BF
        endif

		INSN_180EB2C40:
		local28[0] = patrolTeleportAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180EB2CA7
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_180EB52DF
        endif

		INSN_180EB2CA7:
		local28[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB2CFA
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB52FF
        endif

		INSN_180EB2CFA:
		local21[1] = sequenceAuthoring4
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local35 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local36 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(1, 1) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_180EB2D86
        endif

		if (delayAuthoring == 0)
            goto INSN_180EB531F
        endif

		INSN_180EB2D86:
		local36[0] = delayAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local36) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_180EB2DE2
        endif

		if (inverterAuthoring == 0)
            goto INSN_180EB533F
        endif

		INSN_180EB2DE2:
		local35[0] = inverterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local35) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB2E35
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB535F
        endif

		INSN_180EB2E35:
		local21[2] = sequenceAuthoring5
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local21) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_180EB2E91
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_180EB537F
        endif

		INSN_180EB2E91:
		local20[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		ulong local47 = 0

		repeaterAuthoring..ctor(local47, local20) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local48 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring trySetEntityToFollowTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring()

		trySetEntityToFollowTargetAuthoring..ctor("TargetEntity") //(String outRegister)

		if (trySetEntityToFollowTargetAuthoring == 0)
            goto INSN_180EB2F26
        endif

		if (trySetEntityToFollowTargetAuthoring == 0)
            goto INSN_180EB539F
        endif

		INSN_180EB2F26:
		local48[0] = trySetEntityToFollowTargetAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetEntityPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB2F84
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_180EB53BF
        endif

		INSN_180EB2F84:
		local48[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring followOffsetToBlackboardAuthoring = new ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring()

		followOffsetToBlackboardAuthoring..ctor("FollowOffset") //(String outRegister)

		if (followOffsetToBlackboardAuthoring == 0)
            goto INSN_180EB2FDB
        endif

		if (followOffsetToBlackboardAuthoring == 0)
            goto INSN_180EB53DF
        endif

		INSN_180EB2FDB:
		local48[2] = followOffsetToBlackboardAuthoring
		ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring mapCollisionRadiusToBlackboardAuthoring = new ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring()

		mapCollisionRadiusToBlackboardAuthoring..ctor("MapCollisionRadius") //(String outRegister)

		if (mapCollisionRadiusToBlackboardAuthoring == 0)
            goto INSN_180EB3032
        endif

		if (mapCollisionRadiusToBlackboardAuthoring == 0)
            goto INSN_180EB53FF
        endif

		INSN_180EB3032:
		local48[3] = mapCollisionRadiusToBlackboardAuthoring
		ProjectM.Behaviours.Float3_AddAuthoring float3_AddAuthoring = new ProjectM.Behaviours.Float3_AddAuthoring()

		float3_AddAuthoring..ctor("TargetEntityPos", "FollowOffset", "TargetPos") //(String in0Register, String in1Register, String resultRegister)

		if (float3_AddAuthoring == 0)
            goto INSN_180EB3099
        endif

		if (float3_AddAuthoring == 0)
            goto INSN_180EB541F
        endif

		INSN_180EB3099:
		local48[4] = float3_AddAuthoring
		ProjectM.Behaviours.TryFindFirstWalkableAuthoring tryFindFirstWalkableAuthoring = new ProjectM.Behaviours.TryFindFirstWalkableAuthoring()

		tryFindFirstWalkableAuthoring..ctor("TargetEntityPos", "TargetPos", "MapCollisionRadius", local59) //(String startRegister, String endRegister, String mapCollisionRadiusRegister, String outRegister)

		if (tryFindFirstWalkableAuthoring == 0)
            goto INSN_180EB3105
        endif

		if (tryFindFirstWalkableAuthoring == 0)
            goto INSN_180EB543F
        endif

		INSN_180EB3105:
		local48[5] = tryFindFirstWalkableAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local48) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local62 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local63 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local64 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local65 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local66 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring trySetEntityToFollowTargetAuthoring2 = new ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring()

		trySetEntityToFollowTargetAuthoring2..ctor("TargetEntity") //(String outRegister)

		if (trySetEntityToFollowTargetAuthoring2 == 0)
            goto INSN_180EB31EF
        endif

		if (trySetEntityToFollowTargetAuthoring2 == 0)
            goto INSN_180EB545F
        endif

		INSN_180EB31EF:
		local66[0] = trySetEntityToFollowTargetAuthoring2
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring2..ctor("TargetEntity", "TargetEntityPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB324D
        endif

		if (entityPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB547F
        endif

		INSN_180EB324D:
		local66[1] = entityPositionToBlackboardAuthoring2
		ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring followOffsetToBlackboardAuthoring2 = new ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring()

		followOffsetToBlackboardAuthoring2..ctor("FollowOffset") //(String outRegister)

		if (followOffsetToBlackboardAuthoring2 == 0)
            goto INSN_180EB32A4
        endif

		if (followOffsetToBlackboardAuthoring2 == 0)
            goto INSN_180EB549F
        endif

		INSN_180EB32A4:
		local66[2] = followOffsetToBlackboardAuthoring2
		ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring mapCollisionRadiusToBlackboardAuthoring2 = new ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring()

		mapCollisionRadiusToBlackboardAuthoring2..ctor("MapCollisionRadius") //(String outRegister)

		if (mapCollisionRadiusToBlackboardAuthoring2 == 0)
            goto INSN_180EB32FB
        endif

		if (mapCollisionRadiusToBlackboardAuthoring2 == 0)
            goto INSN_180EB54BF
        endif

		INSN_180EB32FB:
		local66[3] = mapCollisionRadiusToBlackboardAuthoring2
		ProjectM.Behaviours.Float3_AddAuthoring float3_AddAuthoring2 = new ProjectM.Behaviours.Float3_AddAuthoring()

		float3_AddAuthoring2..ctor("TargetEntityPos", "FollowOffset", "TargetPos") //(String in0Register, String in1Register, String resultRegister)

		if (float3_AddAuthoring2 == 0)
            goto INSN_180EB3362
        endif

		if (float3_AddAuthoring2 == 0)
            goto INSN_180EB54DF
        endif

		INSN_180EB3362:
		local66[4] = float3_AddAuthoring2
		ProjectM.Behaviours.TryFindFirstWalkableAuthoring tryFindFirstWalkableAuthoring2 = new ProjectM.Behaviours.TryFindFirstWalkableAuthoring()

		tryFindFirstWalkableAuthoring2..ctor("TargetEntityPos", "TargetPos", "MapCollisionRadius", local77) //(String startRegister, String endRegister, String mapCollisionRadiusRegister, String outRegister)

		if (tryFindFirstWalkableAuthoring2 == 0)
            goto INSN_180EB33CE
        endif

		if (tryFindFirstWalkableAuthoring2 == 0)
            goto INSN_180EB54FF
        endif

		INSN_180EB33CE:
		local66[5] = tryFindFirstWalkableAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring7..ctor(local66) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring7 == 0)
            goto INSN_180EB342A
        endif

		if (sequenceAuthoring7 == 0)
            goto INSN_180EB551F
        endif

		INSN_180EB342A:
		local65[0] = sequenceAuthoring7
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 64 = 64

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_180EB3490
        endif

		if (transitionAuthoring3 == 0)
            goto INSN_180EB553F
        endif

		INSN_180EB3490:
		local65[1] = transitionAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring3..ctor(local65) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring3 == 0)
            goto INSN_180EB34EC
        endif

		if (selectorAuthoring3 == 0)
            goto INSN_180EB555F
        endif

		INSN_180EB34EC:
		local64[0] = selectorAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local64) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB354C
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180EB557F
        endif

		INSN_180EB354C:
		local63[0] = repeaterAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local86 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local87 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local88 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local89 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring entityVelocityToBlackboardAuthoring = new ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring()

		entityVelocityToBlackboardAuthoring..ctor("TargetEntity", "TargetEntityVelocity") //(String entityRegister, String outRegister)

		if (entityVelocityToBlackboardAuthoring == 0)
            goto INSN_180EB3603
        endif

		if (entityVelocityToBlackboardAuthoring == 0)
            goto INSN_180EB559F
        endif

		INSN_180EB3603:
		local89[0] = entityVelocityToBlackboardAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("SubjectPosition") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB365A
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB55BF
        endif

		INSN_180EB365A:
		local89[1] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local94 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local95 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring float3_LengthSqToBlackboardAuthoring = new ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring()

		float3_LengthSqToBlackboardAuthoring..ctor("TargetEntityVelocity", "TargetEntityVelocityLengthSq") //(String inRegister, String outRegister)

		if (float3_LengthSqToBlackboardAuthoring == 0)
            goto INSN_180EB36E9
        endif

		if (float3_LengthSqToBlackboardAuthoring == 0)
            goto INSN_180EB55DF
        endif

		INSN_180EB36E9:
		local95[0] = float3_LengthSqToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local98 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.Float_GreaterThanInstantAuthoring float_GreaterThanInstantAuthoring = new ProjectM.Behaviours.Float_GreaterThanInstantAuthoring()
		ulong local101 = 0

		float_GreaterThanInstantAuthoring..ctor(local101, "TargetEntityVelocityLengthSq") //(Single value, String register)

		if (float_GreaterThanInstantAuthoring == 0)
            goto INSN_180EB3760
        endif

		if (float_GreaterThanInstantAuthoring == 0)
            goto INSN_180EB55FF
        endif

		INSN_180EB3760:
		local98[0] = float_GreaterThanInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local98) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_180EB37B4
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_180EB561F
        endif

		INSN_180EB37B4:
		local95[1] = inverterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring8..ctor(local95) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring8 == 0)
            goto INSN_180EB3810
        endif

		if (sequenceAuthoring8 == 0)
            goto INSN_180EB563F
        endif

		INSN_180EB3810:
		local94[0] = sequenceAuthoring8
		ProjectM.Behaviours.IsBehindInstantAuthoring isBehindInstantAuthoring = new ProjectM.Behaviours.IsBehindInstantAuthoring()
		ulong local107 = 0

		isBehindInstantAuthoring..ctor("SubjectPosition", "TargetEntityPos", "TargetEntityVelocity") //(String position0Register, String position1Register, String direction1Register)

		if (isBehindInstantAuthoring == 0)
            goto INSN_180EB3879
        endif

		if (isBehindInstantAuthoring == 0)
            goto INSN_180EB565F
        endif

		INSN_180EB3879:
		local94[1] = isBehindInstantAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring4 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring4..ctor(local94) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring4 == 0)
            goto INSN_180EB38CC
        endif

		if (selectorAuthoring4 == 0)
            goto INSN_180EB567F
        endif

		INSN_180EB38CC:
		local89[2] = selectorAuthoring4
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring9 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring9..ctor(local89) //(BehaviourTreeNodeAuthoring[] children)



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericImprisonedBehaviour()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x800, local0) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB7385
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring trySetEntityToPrisonCellAuthoring = new ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring()

		trySetEntityToPrisonCellAuthoring..ctor("PrisonCellEntity") //(String outRegister)

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_180EB716B
        endif

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_180EB73A5
        endif

		INSN_180EB716B:
		local4[0] = trySetEntityToPrisonCellAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_180EB71C8
        endif

		if (inverterAuthoring == 0)
            goto INSN_180EB73C5
        endif

		INSN_180EB71C8:
		local3[0] = inverterAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		ulong local11 = 0

		repeaterAuthoring..ctor(local11, local3) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EB721D
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EB73E5
        endif

		INSN_180EB721D:
		local0[1] = repeaterAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB7274
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_180EB7405
        endif

		INSN_180EB7274:
		local0[2] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB72CB
        endif

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_180EB7425
        endif

		INSN_180EB72CB:
		local0[3] = currentPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EB7331
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EB7445
        endif

		INSN_180EB7331:
		local0[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EB7385:

		INSN_180EB73A5:

		INSN_180EB73C5:

		INSN_180EB73E5:

		INSN_180EB7405:

		INSN_180EB7425:

		INSN_180EB7445:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring CreateAlertAlliesNode(System.Boolean alertAllies)

		if (alertAllies != False)
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.AlertAlliesAuthoring alertAlliesAuthoring = new ProjectM.Behaviours.AlertAlliesAuthoring()

		    alertAlliesAuthoring..ctor()

		    if (alertAlliesAuthoring != 0)

		        if (alertAlliesAuthoring == 0)
                    goto INSN_180EAFC9C
                endif
		    endif
            
		    local2[0] = alertAlliesAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(0.5, 0.5) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_180EAFBD1
            endif

		    if (delayAuthoring == 0)
                goto INSN_180EAFCBC
            endif

		    INSN_180EAFBD1:
		    local2[1] = delayAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_180EAFC2D
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_180EAFCDC
            endif

		    INSN_180EAFC2D:
		    local1[0] = sequenceAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local1) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		    return repeaterAuthoring
		endif
        
		ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		succeedAuthoring..ctor()
		return succeedAuthoring

		INSN_180EAFC9C:

		INSN_180EAFCBC:

		INSN_180EAFCDC:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GlobalLogic(ProjectM.PrefabGUID castOptionsPrefabGuid, System.Boolean implementsFollowState, System.Boolean implementsImprisonedState, System.Boolean forceAimInMoveDirection)
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor()

		if (implementsFollowState != False)
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.HasFollowTargetInstantAuthoring hasFollowTargetInstantAuthoring = new ProjectM.Behaviours.HasFollowTargetInstantAuthoring()

		    hasFollowTargetInstantAuthoring..ctor()

		    if (hasFollowTargetInstantAuthoring != 0)

		        if (hasFollowTargetInstantAuthoring == 0)
                    goto INSN_180EB8A1A
                endif
		    endif
            
		    local7[0] = hasFollowTargetInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		    isInStateInstantAuthoring..ctor(256, local10) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB7F3C
            endif

		    if (isInStateInstantAuthoring == 0)
                goto INSN_180EB8A3A
            endif

		    INSN_180EB7F3C:
		    local10[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_180EB7F8F
            endif

		    if (inverterAuthoring == 0)
                goto INSN_180EB8A5A
            endif

		    INSN_180EB7F8F:
		    local7[1] = inverterAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local16 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.IsInFollowModeInstantAuthoring isInFollowModeInstantAuthoring = new ProjectM.Behaviours.IsInFollowModeInstantAuthoring()
		    ulong local19 = 0

		    isInFollowModeInstantAuthoring..ctor(local19) //(FollowMode mode)

		    if (isInFollowModeInstantAuthoring == 0)
                goto INSN_180EB8012
            endif

		    if (isInFollowModeInstantAuthoring == 0)
                goto INSN_180EB8A7A
            endif

		    INSN_180EB8012:
		    local16[0] = isInFollowModeInstantAuthoring
		    ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		    clearAggroAuthoring..ctor()

		    if (clearAggroAuthoring == 0)
                goto INSN_180EB8061
            endif

		    if (clearAggroAuthoring == 0)
                goto INSN_180EB8A9A
            endif

		    INSN_180EB8061:
		    local16[1] = clearAggroAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor()

		    if (transitionAuthoring == 0)
                goto INSN_180EB80C8
            endif

		    if (transitionAuthoring == 0)
                goto INSN_180EB8ABA
            endif

		    INSN_180EB80C8:
		    local16[2] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local16) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_180EB8124
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_180EB8ADA
            endif

		    INSN_180EB8124:
		    local15[0] = sequenceAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local26 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		    ProjectM.Behaviours.IsInFollowModeInstantAuthoring isInFollowModeInstantAuthoring2 = new ProjectM.Behaviours.IsInFollowModeInstantAuthoring()
		    System.Int32 1 = 1

		    isInFollowModeInstantAuthoring2..ctor(1) //(FollowMode mode)

		    if (isInFollowModeInstantAuthoring2 == 0)
                goto INSN_180EB8196
            endif

		    if (isInFollowModeInstantAuthoring2 == 0)
                goto INSN_180EB8AFA
            endif

		    INSN_180EB8196:
		    local26[0] = isInFollowModeInstantAuthoring2
		    ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring2 = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		    System.Int32 2 = 2

		    isInStateInstantAuthoring2..ctor()

		    if (isInStateInstantAuthoring2 == 0)
                goto INSN_180EB81FC
            endif

		    if (isInStateInstantAuthoring2 == 0)
                goto INSN_180EB8B1A
            endif

		    INSN_180EB81FC:
		    local26[1] = isInStateInstantAuthoring2
		    ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring2 = new ProjectM.Behaviours.ClearAggroAuthoring()

		    clearAggroAuthoring2..ctor()

		    if (clearAggroAuthoring2 == 0)
                goto INSN_180EB824B
            endif

		    if (clearAggroAuthoring2 == 0)
                goto INSN_180EB8B3A
            endif

		    INSN_180EB824B:
		    local26[2] = clearAggroAuthoring2
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring2..ctor()

		    if (transitionAuthoring2 == 0)
                goto INSN_180EB82B2
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_180EB8B5A
            endif

		    INSN_180EB82B2:
		    local26[3] = transitionAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local26) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_180EB8305
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_180EB8B7A
            endif

		    INSN_180EB8305:
		    local15[1] = sequenceAuthoring2
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_180EB8359
            endif

		    if (selectorAuthoring == 0)
                goto INSN_180EB8B9A
            endif

		    INSN_180EB8359:
		    local7[2] = selectorAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring3 == 0)
                goto INSN_180EB83B6
            endif

		    if (sequenceAuthoring3 == 0)
                goto INSN_180EB8BBA
            endif

		    INSN_180EB83B6:
		    local6[0] = sequenceAuthoring3
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local6) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		    System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = parallelAuthoring._Children

		    _Children.Add(repeaterAuthoring) //(T item)
		endif
        

		if (implementsImprisonedState == False)
            goto INSN_180EB86C2
        endif
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local44 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local45 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring trySetEntityToPrisonCellAuthoring = new ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring()

		trySetEntityToPrisonCellAuthoring..ctor("PrisonCellEntity") //(String outRegister)

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_180EB84AC
        endif

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_180EB8BDA
        endif

		INSN_180EB84AC:
		local45[0] = trySetEntityToPrisonCellAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local48 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring3 = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring3..ctor(0x800, local48) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring3 == 0)
            goto INSN_180EB8530
        endif

		if (isInStateInstantAuthoring3 == 0)
            goto INSN_180EB8BFA
        endif

		INSN_180EB8530:
		local48[0] = isInStateInstantAuthoring3
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local48) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_180EB8584
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_180EB8C1A
        endif

		INSN_180EB8584:
		local45[1] = inverterAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_180EB85EB
        endif

		if (transitionAuthoring3 == 0)
            goto INSN_180EB8C3A
        endif

		INSN_180EB85EB:
		local45[2] = transitionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local45) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB8647
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_180EB8C5A
        endif

		INSN_180EB8647:
		local44[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local44) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children2 = parallelAuthoring._Children

		_Children2.Add(repeaterAuthoring2) //(T item)

		INSN_180EB86C2:

		[instruction error - managed method being called is null]

		if (repeaterAuthoring2 != 0)
            goto INSN_180EB89A1
        endif
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local61 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local62 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.EvaluateCastOptionsAuthoring evaluateCastOptionsAuthoring = new ProjectM.Behaviours.EvaluateCastOptionsAuthoring()

		evaluateCastOptionsAuthoring..ctor()

		if (evaluateCastOptionsAuthoring == 0)
            goto INSN_180EB8776
        endif

		if (evaluateCastOptionsAuthoring == 0)
            goto INSN_180EB8C7A
        endif

		INSN_180EB8776:
		local62[0] = evaluateCastOptionsAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local67 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.AttackEntityCastOptionAuthoring attackEntityCastOptionAuthoring = new ProjectM.Behaviours.AttackEntityCastOptionAuthoring()

		attackEntityCastOptionAuthoring..ctor()
		attackEntityCastOptionAuthoring.ForceAimInMoveDirection = 0
		attackEntityCastOptionAuthoring.AbilityIndexRegister = local69
		attackEntityCastOptionAuthoring.EntityRegister = "CastOption_TargetEntity"
		attackEntityCastOptionAuthoring.CooldownRegister = "CastOption_Cooldown"
		attackEntityCastOptionAuthoring.InterruptCastOnTargetDeath = "CastOption_InterruptOnTargetDeath"

		if (local69 == 0)
            goto INSN_180EB8C9A
        endif
		local67[0] = attackEntityCastOptionAuthoring
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local67) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_180EB88CA
        endif

		if (succeederAuthoring == 0)
            goto INSN_180EB8CBA
        endif

		INSN_180EB88CA:
		local62[1] = succeederAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local62) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB8926
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_180EB8CDA
        endif

		INSN_180EB8926:
		local61[0] = sequenceAuthoring5
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring3..ctor(1, local61) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children3 = parallelAuthoring._Children

		_Children3.Add(repeaterAuthoring3) //(T item)

		INSN_180EB89A1:
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children4 = parallelAuthoring._Children

		if ( == 0)
            goto INSN_180EB89F6
        endif
		return parallelAuthoring

		INSN_180EB89F6:
		ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		succeedAuthoring..ctor()
		throw new System.NullReferenceException()

		INSN_180EB8A1A:

		INSN_180EB8A3A:

		INSN_180EB8A5A:

		INSN_180EB8A7A:

		INSN_180EB8A9A:

		INSN_180EB8ABA:

		INSN_180EB8ADA:

		INSN_180EB8AFA:

		INSN_180EB8B1A:

		INSN_180EB8B3A:

		INSN_180EB8B5A:

		INSN_180EB8B7A:

		INSN_180EB8B9A:

		INSN_180EB8BBA:

		INSN_180EB8BDA:

		INSN_180EB8BFA:

		INSN_180EB8C1A:

		INSN_180EB8C3A:

		INSN_180EB8C5A:

		INSN_180EB8C7A:

		INSN_180EB8C9A:

		INSN_180EB8CBA:

		INSN_180EB8CDA:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring WithGlobalLogic(ProjectM.Behaviours.BehaviourTreeNodeAuthoring localLogic, ProjectM.PrefabGUID castOptionPrefabGuid, System.Boolean implementsFollowState, System.Boolean implementsImprisonedState, System.Boolean forceAimInMoveDirection)
		System.Int32 local5 = castOptionPrefabGuid.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]

		if (localLogic != 0)

		    if (local8 == 0)
                goto INSN_180EBD042
            endif
		endif
        
		local8[0] = localLogic
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local8) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EBCF2E
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EBD062
        endif

		INSN_180EBCF2E:
		local7[0] = repeaterAuthoring
		ulong local11 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GlobalLogic()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EBCF83
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_180EBD082
        endif

		INSN_180EBCF83:
		local7[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(1, 1, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EBCFE5
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EBD0A2
        endif

		INSN_180EBCFE5:
		local6[0] = parallelAuthoring
		ProjectM.Behaviours.RootAuthoring rootAuthoring = new ProjectM.Behaviours.RootAuthoring()

		rootAuthoring..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)
		return rootAuthoring
		throw new System.NullReferenceException()

		INSN_180EBD042:

		INSN_180EBD062:

		INSN_180EBD082:

		INSN_180EBD0A2:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring WithGlobalLogic(ProjectM.Behaviours.BehaviourTreeNodeAuthoring localLogic, System.Boolean implementsFollowState, System.Boolean implementsImprisonedState, System.Boolean forceAimInMoveDirection)
		ulong local4 = 0

		[instruction error - managed method being called is null]
		forceAimInMoveDirection = implementsImprisonedState
		implementsImprisonedState = implementsFollowState

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring RegenerateHealth(System.Single regenerateHealthFrequency, System.Single regenerateHealthPercentage, System.Int32 regenerateHealthAbsoluteValue, System.Boolean useAbsoluteRegenerateHealthValue)

		if (useAbsoluteRegenerateHealthValue == False)
		    ulong local4 = 0

		    if (regenerateHealthPercentage <= local4)
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		        ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		        succeedAuthoring..ctor()

		        if (succeedAuthoring != 0)

		            if (succeedAuthoring == 0)
                        goto INSN_180EBCBFD
                    endif
		        endif
                
		        local5[0] = succeedAuthoring
		        ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    else
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		        ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()
		        regenerateHealthPercentage = regenerateHealthFrequency

		        delayAuthoring..ctor(regenerateHealthPercentage, regenerateHealthFrequency) //(Single minTime, Single maxTime)

		        if (delayAuthoring != 0)

		            if (delayAuthoring == 0)
                        goto INSN_180EBCC1D
                    endif
		        endif
                
		        local10[0] = delayAuthoring
		        ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring = new ProjectM.Behaviours.HealthChangePercentageAuthoring()

		        healthChangePercentageAuthoring..ctor(regenerateHealthPercentage) //(Single amount)

		        if (healthChangePercentageAuthoring == 0)
                    goto INSN_180EBCA24
                endif

		        if (healthChangePercentageAuthoring == 0)
                    goto INSN_180EBCC3D
                endif

		        INSN_180EBCA24:
		        local10[1] = healthChangePercentageAuthoring
		        ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		        sequenceAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		        if (sequenceAuthoring == 0)
                    goto INSN_180EBCA80
                endif

		        if (sequenceAuthoring == 0)
                    goto INSN_180EBCC5D
                endif

		        INSN_180EBCA80:
		    else
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		        ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()
		        regenerateHealthPercentage = regenerateHealthFrequency

		        delayAuthoring2..ctor(regenerateHealthPercentage, regenerateHealthFrequency) //(Single minTime, Single maxTime)

		        if (delayAuthoring2 != 0)

		            if (delayAuthoring2 == 0)
                        goto INSN_180EBCC7D
                    endif
		        endif
                
		        local18[0] = delayAuthoring2
		        ProjectM.Behaviours.HealthChangeAbsoluteAuthoring healthChangeAbsoluteAuthoring = new ProjectM.Behaviours.HealthChangeAbsoluteAuthoring()

		        healthChangeAbsoluteAuthoring..ctor(regenerateHealthAbsoluteValue) //(Int32 amount)

		        if (healthChangeAbsoluteAuthoring == 0)
                    goto INSN_180EBCB43
                endif

		        if (healthChangeAbsoluteAuthoring == 0)
                    goto INSN_180EBCC9D
                endif

		        INSN_180EBCB43:
		        local18[1] = healthChangeAbsoluteAuthoring
		        ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		        sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		        if (sequenceAuthoring2 == 0)
                    goto INSN_180EBCB9B
                endif

		        if (sequenceAuthoring2 == 0)
                    goto INSN_180EBCCBD
                endif

		        INSN_180EBCB9B:
		    endif
            
		    local17[0] = sequenceAuthoring2
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		endif
        
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		return repeaterAuthoring2
		throw new System.NullReferenceException()

		INSN_180EBCBFD:

		INSN_180EBCC1D:

		INSN_180EBCC3D:

		INSN_180EBCC5D:

		INSN_180EBCC7D:

		INSN_180EBCC9D:

		INSN_180EBCCBD:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring CheckInitialTransitionFromCombatConditions()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.HealthPercentageLessThanInstantAuthoring healthPercentageLessThanInstantAuthoring = new ProjectM.Behaviours.HealthPercentageLessThanInstantAuthoring()

		healthPercentageLessThanInstantAuthoring..ctor("FleeHealthPercentage") //(String register)

		if (healthPercentageLessThanInstantAuthoring != 0)

		    if (healthPercentageLessThanInstantAuthoring == 0)
                goto INSN_180EAF5FB
            endif
		endif
        
		local2[0] = healthPercentageLessThanInstantAuthoring
		ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()
		ulong local7 = 0

		isBusyMonitorAuthoring..ctor(local7) //(Boolean invert)

		if (isBusyMonitorAuthoring == 0)
            goto INSN_180EAF3A7
        endif

		if (isBusyMonitorAuthoring == 0)
            goto INSN_180EAF61B
        endif

		INSN_180EAF3A7:
		local2[1] = isBusyMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_180EAF40E
        endif

		if (transitionAuthoring == 0)
            goto INSN_180EAF63B
        endif

		INSN_180EAF40E:
		local2[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EAF46A
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EAF65B
        endif

		INSN_180EAF46A:
		local1[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local1) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EAF4CB
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EAF67B
        endif

		INSN_180EAF4CB:
		local0[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor("TargetEntity") //(String register)

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_180EAF53F
        endif

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_180EAF69B
        endif

		INSN_180EAF53F:
		local14[0] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local14) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_180EAF596
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_180EAF6BB
        endif

		INSN_180EAF596:
		local0[1] = repeaterAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local21 = 0
		ulong local22 = 0

		parallelAuthoring..ctor(local22, local21, local0) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)
		return parallelAuthoring
		throw new System.NullReferenceException()

		INSN_180EAF5FB:

		INSN_180EAF61B:

		INSN_180EAF63B:

		INSN_180EAF65B:

		INSN_180EAF67B:

		INSN_180EAF69B:

		INSN_180EAF6BB:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring NoLineOfSightCombat(System.Boolean wallhack, System.Single noAggroReturnDelay)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring isBlackboardEntityNullInstantAuthoring = new ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring()

		if (wallhack == False)

		    isBlackboardEntityNullInstantAuthoring..ctor("TargetEntity") //(String inRegister)

		    if (isBlackboardEntityNullInstantAuthoring != 0)

		        if (isBlackboardEntityNullInstantAuthoring == 0)
                    goto INSN_180EBB1C1
                endif
		    endif
            
		    local3[0] = isBlackboardEntityNullInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring isBlackboardEntityNullMonitorAuthoring = new ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring()
		    ulong local10 = 0

		    isBlackboardEntityNullMonitorAuthoring..ctor("TargetEntity", local10) //(String inRegister, Boolean invert)

		    if (isBlackboardEntityNullMonitorAuthoring == 0)
                goto INSN_180EB8FB1
            endif

		    if (isBlackboardEntityNullMonitorAuthoring == 0)
                goto INSN_180EBB1E1
            endif

		    INSN_180EB8FB1:
		    local7[0] = isBlackboardEntityNullMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring deaggroReasonEqualsInstantAuthoring = new ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring()
		    System.Int32 2 = 2

		    deaggroReasonEqualsInstantAuthoring..ctor(2) //(DeaggroReason value)

		    if (deaggroReasonEqualsInstantAuthoring == 0)
                goto INSN_180EB9037
            endif

		    if (deaggroReasonEqualsInstantAuthoring == 0)
                goto INSN_180EBB201
            endif

		    INSN_180EB9037:
		    local12[0] = deaggroReasonEqualsInstantAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(noAggroReturnDelay, noAggroReturnDelay) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_180EB908D
            endif

		    if (delayAuthoring == 0)
                goto INSN_180EBB221
            endif

		    INSN_180EB908D:
		    local12[1] = delayAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_180EB90E9
            endif

		    if (selectorAuthoring == 0)
                goto INSN_180EBB241
            endif

		    INSN_180EB90E9:
		    local11[0] = selectorAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 64 = 64

		    transitionAuthoring..ctor()

		    if (transitionAuthoring == 0)
                goto INSN_180EB914F
            endif

		    if (transitionAuthoring == 0)
                goto INSN_180EBB261
            endif

		    INSN_180EB914F:
		    local11[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_180EB91A2
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_180EBB281
            endif

		    INSN_180EB91A2:
		    local7[1] = sequenceAuthoring
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		    ulong local24 = 0
		    ulong local25 = 0
		    System.Int32 2 = 2

		    parallelAuthoring..ctor(2, local25, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		    if (parallelAuthoring == 0)
                goto INSN_180EB9209
            endif

		    if (parallelAuthoring == 0)
                goto INSN_180EBB2A1
            endif

		    INSN_180EB9209:
		    local6[0] = parallelAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring2..ctor()

		    if (transitionAuthoring2 == 0)
                goto INSN_180EB926F
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_180EBB2C1
            endif

		    INSN_180EB926F:
		    local6[1] = transitionAuthoring2
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring2..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring2 == 0)
                goto INSN_180EB92C3
            endif

		    if (selectorAuthoring2 == 0)
                goto INSN_180EBB2E1
            endif

		    INSN_180EB92C3:
		    local3[1] = selectorAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_180EB9320
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_180EBB301
            endif

		    INSN_180EB9320:
		    local2[0] = sequenceAuthoring2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local32 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		    ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()

		    isBusyMonitorAuthoring..ctor(True) //(Boolean invert)

		    if (isBusyMonitorAuthoring == 0)
                goto INSN_180EB9391
            endif

		    if (isBusyMonitorAuthoring == 0)
                goto INSN_180EBB321
            endif

		    INSN_180EB9391:
		    local32[0] = isBusyMonitorAuthoring
		    ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring entityInPathfindingLineOfSightMonitorAuthoring = new ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring()
		    ulong local36 = 0

		    entityInPathfindingLineOfSightMonitorAuthoring..ctor(local36, "TargetEntity", True) //(Boolean ignoreSize, String entityRegister, Boolean invert)

		    if (entityInPathfindingLineOfSightMonitorAuthoring == 0)
                goto INSN_180EB93EF
            endif

		    if (entityInPathfindingLineOfSightMonitorAuthoring == 0)
                goto INSN_180EBB341
            endif

		    INSN_180EB93EF:
		    local32[1] = entityInPathfindingLineOfSightMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local37 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		    elapsedTimeToBlackboardAuthoring..ctor("CombatPathfindingStartTime") //(String register)

		    if (elapsedTimeToBlackboardAuthoring == 0)
                goto INSN_180EB9465
            endif

		    if (elapsedTimeToBlackboardAuthoring == 0)
                goto INSN_180EBB361
            endif

		    INSN_180EB9465:
		    local37[0] = elapsedTimeToBlackboardAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local41 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local42 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		    entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_180EB951E
            endif

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_180EBB381
            endif

		    INSN_180EB951E:
		    local43[0] = entityPositionToBlackboardAuthoring
		    ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		    findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", 0x4B0) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EB9583
            endif

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EBB3A1
            endif

		    INSN_180EB9583:
		    local43[1] = findPathToPositionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring3 == 0)
                goto INSN_180EB95DF
            endif

		    if (sequenceAuthoring3 == 0)
                goto INSN_180EBB3C1
            endif

		    INSN_180EB95DF:
		    local42[0] = sequenceAuthoring3
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local49 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring removeEntityFromAggroListsAuthoring = new ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring()

		    removeEntityFromAggroListsAuthoring..ctor("TargetEntity") //(String entityRegister)

		    if (removeEntityFromAggroListsAuthoring == 0)
                goto INSN_180EB9653
            endif

		    if (removeEntityFromAggroListsAuthoring == 0)
                goto INSN_180EBB3E1
            endif

		    INSN_180EB9653:
		    local49[0] = removeEntityFromAggroListsAuthoring
		    ProjectM.Behaviours.ClearEntityAuthoring clearEntityAuthoring = new ProjectM.Behaviours.ClearEntityAuthoring()

		    clearEntityAuthoring..ctor("TargetEntity") //(String register)

		    if (clearEntityAuthoring == 0)
                goto INSN_180EB96A9
            endif

		    if (clearEntityAuthoring == 0)
                goto INSN_180EBB401
            endif

		    INSN_180EB96A9:
		    local49[1] = clearEntityAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring3..ctor()

		    if (transitionAuthoring3 == 0)
                goto INSN_180EB970F
            endif

		    if (transitionAuthoring3 == 0)
                goto INSN_180EBB421
            endif

		    INSN_180EB970F:
		    local49[2] = transitionAuthoring3
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring4..ctor(local49) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring4 == 0)
                goto INSN_180EB9762
            endif

		    if (sequenceAuthoring4 == 0)
                goto INSN_180EBB441
            endif

		    INSN_180EB9762:
		    local42[1] = sequenceAuthoring4
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring3..ctor(local42) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring3 == 0)
                goto INSN_180EB97BF
            endif

		    if (selectorAuthoring3 == 0)
                goto INSN_180EBB461
            endif

		    INSN_180EB97BF:
		    local41[0] = selectorAuthoring3
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local60 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local61 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		    timePassedSinceInstantAuthoring..ctor(noAggroReturnDelay, "CombatPathfindingStartTime") //(Double timeInSeconds, String register)

		    if (timePassedSinceInstantAuthoring == 0)
                goto INSN_180EB9852
            endif

		    if (timePassedSinceInstantAuthoring == 0)
                goto INSN_180EBB481
            endif

		    INSN_180EB9852:
		    local61[0] = timePassedSinceInstantAuthoring
		    ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		    pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		    if (pullPathAuthoring == 0)
                goto INSN_180EB98A9
            endif

		    if (pullPathAuthoring == 0)
                goto INSN_180EBB4A1
            endif

		    INSN_180EB98A9:
		    local61[1] = pullPathAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring4 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring4..ctor(local61) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring4 == 0)
                goto INSN_180EB9905
            endif

		    if (selectorAuthoring4 == 0)
                goto INSN_180EBB4C1
            endif

		    INSN_180EB9905:
		    local60[0] = selectorAuthoring4
		    ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		    succeederAuthoring..ctor(local60) //(BehaviourTreeNodeAuthoring[] children)

		    if (succeederAuthoring == 0)
                goto INSN_180EB9959
            endif

		    if (succeederAuthoring == 0)
                goto INSN_180EBB4E1
            endif

		    INSN_180EB9959:
		    local41[1] = succeederAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring2..ctor(1, 1) //(Single minTime, Single maxTime)

		    if (delayAuthoring2 == 0)
                goto INSN_180EB99B4
            endif

		    if (delayAuthoring2 == 0)
                goto INSN_180EBB501
            endif

		    INSN_180EB99B4:
		    local41[2] = delayAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring5..ctor(local41) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring5 == 0)
                goto INSN_180EB9A11
            endif

		    if (sequenceAuthoring5 == 0)
                goto INSN_180EBB521
            endif

		    INSN_180EB9A11:
		    local40[0] = sequenceAuthoring5
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local40) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring == 0)
                goto INSN_180EB9A6A
            endif

		    if (repeaterAuthoring == 0)
                goto INSN_180EBB541
            endif

		    INSN_180EB9A6A:
		    local37[1] = repeaterAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring6..ctor(local37) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring6 == 0)
                goto INSN_180EB9AC0
            endif

		    if (sequenceAuthoring6 == 0)
                goto INSN_180EBB561
            endif

		    INSN_180EB9AC0:
		    local32[2] = sequenceAuthoring6
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local78 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		    ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring2 = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		    elapsedTimeToBlackboardAuthoring2..ctor("CombatPathfindingStartTime") //(String register)

		    if (elapsedTimeToBlackboardAuthoring2 == 0)
                goto INSN_180EB9B35
            endif

		    if (elapsedTimeToBlackboardAuthoring2 == 0)
                goto INSN_180EBB581
            endif

		    INSN_180EB9B35:
		    local78[0] = elapsedTimeToBlackboardAuthoring2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local81 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local82 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local83 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring2 = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		    timePassedSinceInstantAuthoring2..ctor(noAggroReturnDelay, "CombatPathfindingStartTime") //(Double timeInSeconds, String register)

		    if (timePassedSinceInstantAuthoring2 == 0)
                goto INSN_180EB9BD4
            endif

		    if (timePassedSinceInstantAuthoring2 == 0)
                goto INSN_180EBB5A1
            endif

		    INSN_180EB9BD4:
		    local83[0] = timePassedSinceInstantAuthoring2
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring4 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 64 = 64

		    transitionAuthoring4..ctor()

		    if (transitionAuthoring4 == 0)
                goto INSN_180EB9C3B
            endif

		    if (transitionAuthoring4 == 0)
                goto INSN_180EBB5C1
            endif

		    INSN_180EB9C3B:
		    local83[1] = transitionAuthoring4
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring7..ctor(local83) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring7 == 0)
                goto INSN_180EB9C98
            endif

		    if (sequenceAuthoring7 == 0)
                goto INSN_180EBB5E1
            endif

		    INSN_180EB9C98:
		    local82[0] = sequenceAuthoring7
		    ProjectM.Behaviours.HasPathInstantAuthoring hasPathInstantAuthoring = new ProjectM.Behaviours.HasPathInstantAuthoring()

		    hasPathInstantAuthoring..ctor()

		    if (hasPathInstantAuthoring == 0)
                goto INSN_180EB9CE7
            endif

		    if (hasPathInstantAuthoring == 0)
                goto INSN_180EBB601
            endif

		    INSN_180EB9CE7:
		    local82[1] = hasPathInstantAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring5 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring5..ctor(local82) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring5 == 0)
                goto INSN_180EB9D44
            endif

		    if (selectorAuthoring5 == 0)
                goto INSN_180EBB621
            endif

		    INSN_180EB9D44:
		    local81[0] = selectorAuthoring5
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		    ulong local96 = 0

		    repeaterAuthoring2..ctor(local96, local81) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring2 == 0)
                goto INSN_180EB9D9C
            endif

		    if (repeaterAuthoring2 == 0)
                goto INSN_180EBB641
            endif

		    INSN_180EB9D9C:
		    local78[1] = repeaterAuthoring2
		    ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		    ulong local99 = 0

		    followPathAuthoring..ctor(local99) //(String pathRequestEntityRegister)

		    if (followPathAuthoring == 0)
                goto INSN_180EB9DEE
            endif

		    if (followPathAuthoring == 0)
                goto INSN_180EBB661
            endif

		    INSN_180EB9DEE:
		    local78[2] = followPathAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local100 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local101 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local102 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local103 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local104 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring isBlackboardEntityNullInstantAuthoring2 = new ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring()

		    isBlackboardEntityNullInstantAuthoring2..ctor("TargetEntity") //(String inRegister)

		    if (isBlackboardEntityNullInstantAuthoring2 == 0)
                goto INSN_180EB9EB3
            endif

		    if (isBlackboardEntityNullInstantAuthoring2 == 0)
                goto INSN_180EBB681
            endif

		    INSN_180EB9EB3:
		    local104[0] = isBlackboardEntityNullInstantAuthoring2
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local104) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_180EB9F12
            endif

		    if (inverterAuthoring == 0)
                goto INSN_180EBB6A1
            endif

		    INSN_180EB9F12:
		    local103[0] = inverterAuthoring
		    ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring entityInLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring()

		    entityInLineOfSightInstantAuthoring..ctor("TargetEntity") //(String entityRegister)

		    if (entityInLineOfSightInstantAuthoring == 0)
                goto INSN_180EB9F69
            endif

		    if (entityInLineOfSightInstantAuthoring == 0)
                goto INSN_180EBB6C1
            endif

		    INSN_180EB9F69:
		    local103[1] = entityInLineOfSightInstantAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring8..ctor(local103) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring8 == 0)
                goto INSN_180EB9FC5
            endif

		    if (sequenceAuthoring8 == 0)
                goto INSN_180EBB6E1
            endif

		    INSN_180EB9FC5:
		    local102[0] = sequenceAuthoring8
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring2..ctor(local102) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring2 == 0)
                goto INSN_180EBA023
            endif

		    if (inverterAuthoring2 == 0)
                goto INSN_180EBB701
            endif

		    INSN_180EBA023:
		    local101[0] = inverterAuthoring2
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 1 = 1

		    repeaterAuthoring3..ctor(1, local101) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring3 == 0)
                goto INSN_180EBA084
            endif

		    if (repeaterAuthoring3 == 0)
                goto INSN_180EBB721
            endif

		    INSN_180EBA084:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition(System.Int32 maxExpansionsOverride)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EBC092
            endif
		endif
        
		local1[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180EBC047
        endif

		if (followPathAuthoring == 0)
            goto INSN_180EBC0B2
        endif

		INSN_180EBC047:
		local1[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EBC092:

		INSN_180EBC0B2:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition(System.Single recalculationFrequency, System.Int32 maxExpansionsOverride)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EBC72F
            endif
		endif
        
		local2[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_180EBC40D
        endif

		if (pullPathAuthoring == 0)
            goto INSN_180EBC74F
        endif

		INSN_180EBC40D:
		local2[1] = pullPathAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(recalculationFrequency, recalculationFrequency) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_180EBC4A8
        endif

		if (delayAuthoring == 0)
            goto INSN_180EBC76F
        endif

		INSN_180EBC4A8:
		local9[0] = delayAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EBC50F
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_180EBC78F
        endif

		INSN_180EBC50F:
		local9[1] = findPathToPositionAuthoring2
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_180EBC566
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_180EBC7AF
        endif

		INSN_180EBC566:
		local9[2] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_180EBC5C2
        endif

		if (sequenceAuthoring == 0)
            goto INSN_180EBC7CF
        endif

		INSN_180EBC5C2:
		local8[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring..ctor(1, local8) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_180EBC623
        endif

		if (repeaterAuthoring == 0)
            goto INSN_180EBC7EF
        endif

		INSN_180EBC623:
		local7[0] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		ulong local22 = 0

		followPathAuthoring..ctor(local22) //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180EBC675
        endif

		if (followPathAuthoring == 0)
            goto INSN_180EBC80F
        endif

		INSN_180EBC675:
		local7[1] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local25 = 0
		ulong local26 = 0

		parallelAuthoring..ctor(local26, local25, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_180EBC6D3
        endif

		if (parallelAuthoring == 0)
            goto INSN_180EBC82F
        endif

		INSN_180EBC6D3:
		local2[2] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_180EBC72F:

		INSN_180EBC74F:

		INSN_180EBC76F:

		INSN_180EBC78F:

		INSN_180EBC7AF:

		INSN_180EBC7CF:

		INSN_180EBC7EF:

		INSN_180EBC80F:

		INSN_180EBC82F:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition(System.Single recalculationFrequency)
		System.Int32 -1 = 4294967295

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(recalculationFrequency, -1) //(Single recalculationFrequency, Int32 maxExpansionsOverride)
		return behaviourTreeNodeAuthoring



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_180EBC249
            endif
		endif
        
		local0[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180EBC203
        endif

		if (followPathAuthoring == 0)
            goto INSN_180EBC269
        endif

		INSN_180EBC203:
		local0[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EBC249:

		INSN_180EBC269:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathAwayFromTargetPosition(System.Single minFleeDistanceFromTarget, System.Single maxFleeDistanceFromTarget)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.RandomFloatToBlackboardAuthoring randomFloatToBlackboardAuthoring = new ProjectM.Behaviours.RandomFloatToBlackboardAuthoring()
		maxFleeDistanceFromTarget = minFleeDistanceFromTarget

		randomFloatToBlackboardAuthoring..ctor(maxFleeDistanceFromTarget, maxFleeDistanceFromTarget, "FleeDistance") //(Single minInclusive, Single maxExclusive, String register)

		if (randomFloatToBlackboardAuthoring != 0)

		    if (randomFloatToBlackboardAuthoring == 0)
                goto INSN_180EBBEB7
            endif
		endif
        
		local2[0] = randomFloatToBlackboardAuthoring
		ProjectM.Behaviours.FindPathAwayFromPositionAuthoring findPathAwayFromPositionAuthoring = new ProjectM.Behaviours.FindPathAwayFromPositionAuthoring()

		findPathAwayFromPositionAuthoring..ctor("FleeDistance", "TargetPos", "PathRequestId") //(String targetDistanceRegister, String positionRegister, String pathRequestEntityRegister)

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_180EBBE0C
        endif

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_180EBBED7
        endif

		INSN_180EBBE0C:
		local2[1] = findPathAwayFromPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_180EBBE63
        endif

		if (followPathAuthoring == 0)
            goto INSN_180EBBEF7
        endif

		INSN_180EBBE63:
		local2[2] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EBBEB7:

		INSN_180EBBED7:

		INSN_180EBBEF7:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring SetFleeHealthPercentage(System.Int32 minFleeHealthPercentage, System.Int32 maxFleeHealthPercentage)

		if (minFleeHealthPercentage != maxFleeHealthPercentage)
		    ProjectM.Behaviours.RandomIntToBlackboardAuthoring randomIntToBlackboardAuthoring = new ProjectM.Behaviours.RandomIntToBlackboardAuthoring()
		    maxFleeHealthPercentage = minFleeHealthPercentage

		    randomIntToBlackboardAuthoring..ctor(maxFleeHealthPercentage, maxFleeHealthPercentage, "FleeHealthPercentage") //(Int32 minInclusive, Int32 maxExclusive, String register)
		    return randomIntToBlackboardAuthoring
		endif
        
		ProjectM.Behaviours.Int_SetAuthoring int_SetAuthoring = new ProjectM.Behaviours.Int_SetAuthoring()
		maxFleeHealthPercentage = minFleeHealthPercentage

		int_SetAuthoring..ctor(maxFleeHealthPercentage, "FleeHealthPercentage") //(Int32 value, String register)
		return int_SetAuthoring



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring CheckFleeOrCombat(System.Boolean fleeImmediately, ProjectM.Behaviours.GenericEnemyState combatState)
		System.Int32 local2 = combatState.value__

		if (fleeImmediately == False)
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor()
		    return transitionAuthoring
		endif
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor("TargetEntity") //(String register)

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_180EAF12C
        endif

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_180EAF1DA
        endif

		INSN_180EAF12C:
		local5[0] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_180EAF18F
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_180EAF1FA
        endif

		INSN_180EAF18F:
		local5[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_180EAF1DA:

		INSN_180EAF1FA:


