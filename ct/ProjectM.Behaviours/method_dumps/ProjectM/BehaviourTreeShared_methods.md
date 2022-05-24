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
                goto INSN_1826A0A6F
            endif
		endif
        
		local5[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.Bool_IsTrueInstantAuthoring bool_IsTrueInstantAuthoring = new ProjectM.Behaviours.Bool_IsTrueInstantAuthoring()

		bool_IsTrueInstantAuthoring..ctor("HasBeenIdle") //(String register)

		if (bool_IsTrueInstantAuthoring == 0)
            goto INSN_18269FF6A
        endif

		if (bool_IsTrueInstantAuthoring == 0)
            goto INSN_1826A0A8F
        endif

		INSN_18269FF6A:
		local9[0] = bool_IsTrueInstantAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_18269FFB9
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_1826A0AAF
        endif

		INSN_18269FFB9:
		local9[1] = clearAggroAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_1826A0008
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_1826A0ACF
        endif

		INSN_1826A0008:
		local9[2] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_1826A0057
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_1826A0AEF
        endif

		INSN_1826A0057:
		local9[3] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1826A00B3
        endif

		if (sequenceAuthoring == 0)
            goto INSN_1826A0B0F
        endif

		INSN_1826A00B3:
		local8[0] = sequenceAuthoring
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local8) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_1826A0107
        endif

		if (succeederAuthoring == 0)
            goto INSN_1826A0B2F
        endif

		INSN_1826A0107:
		local5[1] = succeederAuthoring
		ProjectM.Behaviours.Bool_SetAuthoring bool_SetAuthoring = new ProjectM.Behaviours.Bool_SetAuthoring()

		bool_SetAuthoring..ctor(True, "HasBeenIdle") //(Boolean value, String register)

		if (bool_SetAuthoring == 0)
            goto INSN_1826A0160
        endif

		if (bool_SetAuthoring == 0)
            goto INSN_1826A0B4F
        endif

		INSN_1826A0160:
		local5[2] = bool_SetAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local26 = 0

		setMoveSpeedAuthoring..ctor(local26) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1826A01B2
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1826A0B6F
        endif

		INSN_1826A01B2:
		local5[3] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local27 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_1826A0235
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_1826A0B8F
        endif

		INSN_1826A0235:
		local28[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local31 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_1826A02AA
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_1826A0BAF
        endif

		INSN_1826A02AA:
		local31[0] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1826A0311
        endif

		if (transitionAuthoring == 0)
            goto INSN_1826A0BCF
        endif

		INSN_1826A0311:
		local31[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local31) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_1826A0365
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_1826A0BEF
        endif

		INSN_1826A0365:
		local28[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_1826A03C2
        endif

		if (selectorAuthoring == 0)
            goto INSN_1826A0C0F
        endif

		INSN_1826A03C2:
		local27[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_1826A0431
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_1826A0C2F
        endif

		INSN_1826A0431:
		local40[0] = hasAlertTargetMonitorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_1826A04A6
        endif

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_1826A0C4F
        endif

		INSN_1826A04A6:
		local43[0] = currentPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 4 = 4

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_1826A050D
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_1826A0C6F
        endif

		INSN_1826A050D:
		local43[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_1826A0561
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_1826A0C8F
        endif

		INSN_1826A0561:
		local40[1] = sequenceAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local40) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_1826A05B5
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_1826A0CAF
        endif

		INSN_1826A05B5:
		local27[1] = selectorAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local52 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local53 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.ShouldWanderWhenIdleInstantAuthoring shouldWanderWhenIdleInstantAuthoring = new ProjectM.Behaviours.ShouldWanderWhenIdleInstantAuthoring()

		shouldWanderWhenIdleInstantAuthoring..ctor()

		if (shouldWanderWhenIdleInstantAuthoring == 0)
            goto INSN_1826A0635
        endif

		if (shouldWanderWhenIdleInstantAuthoring == 0)
            goto INSN_1826A0CCF
        endif

		INSN_1826A0635:
		local53[0] = shouldWanderWhenIdleInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local56 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local57 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()
		maxWanderDistanceFromHome = maxIdleChillTime
		maxIdleChillTime = minIdleChillTime

		delayAuthoring..ctor(maxIdleChillTime, maxWanderDistanceFromHome) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_1826A06BE
        endif

		if (delayAuthoring == 0)
            goto INSN_1826A0CEF
        endif

		INSN_1826A06BE:
		local57[0] = delayAuthoring
		ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring setPosToRandomTileAroundBlackboardPosAuthoring = new ProjectM.Behaviours.SetPosToRandomTileAroundBlackboardPosAuthoring()
		maxIdleChillTime = maxWanderDistanceFromHome

		setPosToRandomTileAroundBlackboardPosAuthoring..ctor(maxIdleChillTime, maxWanderDistanceFromHome, "HomePos", local62) //(Single minRadius, Single maxRadius, String inRegister, String outRegister)

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_1826A072D
        endif

		if (setPosToRandomTileAroundBlackboardPosAuthoring == 0)
            goto INSN_1826A0D0F
        endif

		INSN_1826A072D:
		local57[1] = setPosToRandomTileAroundBlackboardPosAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(10, 500) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A077B
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A0D2F
        endif

		INSN_1826A077B:
		local57[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local57) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_1826A07D8
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_1826A0D4F
        endif

		INSN_1826A07D8:
		local56[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local56) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_1826A0832
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1826A0D6F
        endif

		INSN_1826A0832:
		local53[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local53) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_1826A088F
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_1826A0D8F
        endif

		INSN_1826A088F:
		local52[0] = sequenceAuthoring5
		ProjectM.Behaviours.LookAlongSpawnRotationAuthoring lookAlongSpawnRotationAuthoring = new ProjectM.Behaviours.LookAlongSpawnRotationAuthoring()

		lookAlongSpawnRotationAuthoring..ctor(True) //(Boolean succeedOnCompletion)

		if (lookAlongSpawnRotationAuthoring == 0)
            goto INSN_1826A08E2
        endif

		if (lookAlongSpawnRotationAuthoring == 0)
            goto INSN_1826A0DAF
        endif

		INSN_1826A08E2:
		local52[1] = lookAlongSpawnRotationAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring3..ctor(local52) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring3 == 0)
            goto INSN_1826A0936
        endif

		if (selectorAuthoring3 == 0)
            goto INSN_1826A0DCF
        endif

		INSN_1826A0936:
		local27[2] = selectorAuthoring3
		ulong local76 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.RegenerateHealth()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1826A0990
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1826A0DEF
        endif

		INSN_1826A0990:
		local27[3] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(1, local76, local27) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_1826A09F2
        endif

		if (parallelAuthoring == 0)
            goto INSN_1826A0E0F
        endif

		INSN_1826A09F2:
		local5[4] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring6
		throw new System.NullReferenceException()

		INSN_1826A0A6F:

		INSN_1826A0A8F:

		INSN_1826A0AAF:

		INSN_1826A0ACF:

		INSN_1826A0AEF:

		INSN_1826A0B0F:

		INSN_1826A0B2F:

		INSN_1826A0B4F:

		INSN_1826A0B6F:

		INSN_1826A0B8F:

		INSN_1826A0BAF:

		INSN_1826A0BCF:

		INSN_1826A0BEF:

		INSN_1826A0C0F:

		INSN_1826A0C2F:

		INSN_1826A0C4F:

		INSN_1826A0C6F:

		INSN_1826A0C8F:

		INSN_1826A0CAF:

		INSN_1826A0CCF:

		INSN_1826A0CEF:

		INSN_1826A0D0F:

		INSN_1826A0D2F:

		INSN_1826A0D4F:

		INSN_1826A0D6F:

		INSN_1826A0D8F:

		INSN_1826A0DAF:

		INSN_1826A0DCF:

		INSN_1826A0DEF:

		INSN_1826A0E0F:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericAlertBehaviour()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 4 = 4

		isInStateInstantAuthoring..ctor(4, local0) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18269A2D6
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_182699D4E
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_18269A2F6
        endif

		INSN_182699D4E:
		local4[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182699DB4
        endif

		if (transitionAuthoring == 0)
            goto INSN_18269A316
        endif

		INSN_182699DB4:
		local4[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182699E10
        endif

		if (selectorAuthoring == 0)
            goto INSN_18269A336
        endif

		INSN_182699E10:
		local3[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring trySetEntityToPrimaryAlertTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAlertTargetAuthoring()

		trySetEntityToPrimaryAlertTargetAuthoring..ctor("TargetEntity") //(String register)

		if (trySetEntityToPrimaryAlertTargetAuthoring == 0)
            goto INSN_182699E98
        endif

		if (trySetEntityToPrimaryAlertTargetAuthoring == 0)
            goto INSN_18269A356
        endif

		INSN_182699E98:
		local12[0] = trySetEntityToPrimaryAlertTargetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_182699EFE
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18269A376
        endif

		INSN_182699EFE:
		local12[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_182699F5A
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_18269A396
        endif

		INSN_182699F5A:
		local11[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local11) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182699FB2
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18269A3B6
        endif

		INSN_182699FB2:
		local3[1] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring entityInPathfindingLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInPathfindingLineOfSightInstantAuthoring()

		entityInPathfindingLineOfSightInstantAuthoring..ctor(True, "TargetEntity") //(Boolean ignoreSize, String entityRegister)

		if (entityInPathfindingLineOfSightInstantAuthoring == 0)
            goto INSN_18269A050
        endif

		if (entityInPathfindingLineOfSightInstantAuthoring == 0)
            goto INSN_18269A3D6
        endif

		INSN_18269A050:
		local23[0] = entityInPathfindingLineOfSightInstantAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269A0AE
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269A3F6
        endif

		INSN_18269A0AE:
		local23[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local23) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18269A10A
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18269A416
        endif

		INSN_18269A10A:
		local22[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local22) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18269A16B
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18269A436
        endif

		INSN_18269A16B:
		local21[0] = repeaterAuthoring2
		ProjectM.Behaviours.LookAtPositionAuthoring lookAtPositionAuthoring = new ProjectM.Behaviours.LookAtPositionAuthoring()
		ulong local34 = 0

		lookAtPositionAuthoring..ctor(local34, "TargetPos") //(Boolean succeedOnCompletion, String register)

		if (lookAtPositionAuthoring == 0)
            goto INSN_18269A1C4
        endif

		if (lookAtPositionAuthoring == 0)
            goto INSN_18269A456
        endif

		INSN_18269A1C4:
		local21[1] = lookAtPositionAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local36 = 0
		ulong local37 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local37, 2, local21) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18269A221
        endif

		if (parallelAuthoring == 0)
            goto INSN_18269A476
        endif

		INSN_18269A221:
		local3[2] = parallelAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring2 = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring2..ctor(2, 2, local3) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring2 == 0)
            goto INSN_18269A27E
        endif

		if (parallelAuthoring2 == 0)
            goto INSN_18269A496
        endif

		INSN_18269A27E:
		local0[1] = parallelAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_18269A2D6:

		INSN_18269A2F6:

		INSN_18269A316:

		INSN_18269A336:

		INSN_18269A356:

		INSN_18269A376:

		INSN_18269A396:

		INSN_18269A3B6:

		INSN_18269A3D6:

		INSN_18269A3F6:

		INSN_18269A416:

		INSN_18269A436:

		INSN_18269A456:

		INSN_18269A476:

		INSN_18269A496:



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
                goto INSN_18269AC16
            endif
		endif
        
		local7[0] = entityInPathfindingLineOfSightInstantAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269A6BA
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269AC36
        endif

		INSN_18269A6BA:
		local7[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18269A716
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18269AC56
        endif

		INSN_18269A716:
		local6[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring..ctor(1, local6) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18269A777
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18269AC76
        endif

		INSN_18269A777:
		local5[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		System.Single combatAreaRelocationDistance = relocationSettings.CombatAreaRelocationDistance
		ProjectM.Behaviours.GenericCombatMovementAuthoring genericCombatMovementAuthoring = new ProjectM.Behaviours.GenericCombatMovementAuthoring()

		genericCombatMovementAuthoring..ctor(combatAreaRelocationDistance, 1, "TargetEntity", local23) //(Single combatAreaRelocateDistance, Single collisionChangeDirectionCooldown, String entityRegister, String exitReasonRegister)

		if (genericCombatMovementAuthoring == 0)
            goto INSN_18269A83C
        endif

		if (genericCombatMovementAuthoring == 0)
            goto INSN_18269AC96
        endif

		INSN_18269A83C:
		local18[0] = genericCombatMovementAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()
		ulong local27 = 0

		isBusyMonitorAuthoring..ctor(local27) //(Boolean invert)

		if (isBusyMonitorAuthoring == 0)
            goto INSN_18269A8AB
        endif

		if (isBusyMonitorAuthoring == 0)
            goto INSN_18269ACB6
        endif

		INSN_18269A8AB:
		local24[0] = isBusyMonitorAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_18269A8FE
        endif

		if (inverterAuthoring == 0)
            goto INSN_18269ACD6
        endif

		INSN_18269A8FE:
		local18[1] = inverterAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18269A965
        endif

		if (transitionAuthoring == 0)
            goto INSN_18269ACF6
        endif

		INSN_18269A965:
		local18[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18269A9C1
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18269AD16
        endif

		INSN_18269A9C1:
		local17[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring2..ctor(1, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18269AA19
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18269AD36
        endif

		INSN_18269AA19:
		local5[1] = repeaterAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local37 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(1, local37, local5) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18269AA82
        endif

		if (parallelAuthoring == 0)
            goto INSN_18269AD56
        endif

		INSN_18269AA82:
		local4[0] = parallelAuthoring
		combatAreaRelocationDistance = leaveDelay_noAggro

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.NoLineOfSightCombat(wallhack, combatAreaRelocationDistance) //(Boolean wallhack, Single noAggroReturnDelay)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18269AACB
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18269AD76
        endif

		INSN_18269AACB:
		local4[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 8 = 8

		isInStateInstantAuthoring..ctor(8, local43) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_18269AB6C
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_18269AD96
        endif

		INSN_18269AB6C:
		local43[0] = isInStateInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.Combat(alertAllies, selectorAuthoring) //(Boolean alertAllies, BehaviourTreeNodeAuthoring combatLoop)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18269ABB4
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18269ADB6
        endif

		INSN_18269ABB4:
		local43[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_18269AC16:

		INSN_18269AC36:

		INSN_18269AC56:

		INSN_18269AC76:

		INSN_18269AC96:

		INSN_18269ACB6:

		INSN_18269ACD6:

		INSN_18269ACF6:

		INSN_18269AD16:

		INSN_18269AD36:

		INSN_18269AD56:

		INSN_18269AD76:

		INSN_18269AD96:

		INSN_18269ADB6:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericCombatRelocateBehaviour(ProjectM.RelocationSettingsAsset relocationSettings, System.Boolean alertAllies)

		[instruction error - managed method being called is null]

		if (relocationSettings == 0)

		    if (relocationSettings == 0)
		    else
		    endif
            

		    if (1 != 0)
                goto INSN_18269B00A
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
            goto INSN_18269B090
        endif

		if (int_EqualsInstantAuthoring == 0)
            goto INSN_18269BF7F
        endif

		INSN_18269B090:
		local14[0] = int_EqualsInstantAuthoring
		ProjectM.Behaviours.Relocate_Stuck_FindPosAuthoring relocate_Stuck_FindPosAuthoring = new ProjectM.Behaviours.Relocate_Stuck_FindPosAuthoring()

		relocate_Stuck_FindPosAuthoring..ctor("TargetEntity", "TargetPos") //(String targetEntityRegister, String outRegister)

		if (relocate_Stuck_FindPosAuthoring == 0)
            goto INSN_18269B0EE
        endif

		if (relocate_Stuck_FindPosAuthoring == 0)
            goto INSN_18269BF9F
        endif

		INSN_18269B0EE:
		local14[1] = relocate_Stuck_FindPosAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()
		ulong local21 = 0
		System.Int32 -1 = 4294967295

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_18269B155
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_18269BFBF
        endif

		INSN_18269B155:
		local14[2] = findPathToPositionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local14) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18269B1B1
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18269BFDF
        endif

		INSN_18269B1B1:
		local13[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		System.Single combatAreaRelocationDistance = relocationSettings.CombatAreaRelocationDistance
		ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring relocate_CombatArea_FindPosAuthoring = new ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring()

		relocate_CombatArea_FindPosAuthoring..ctor(combatAreaRelocationDistance, 45, "IdleDisruptedPos", local29, local28) //(Single combatAreaDistance, Single minAngle, String homePosRegister, String targetEntityRegister, String outRegister)

		if (relocate_CombatArea_FindPosAuthoring == 0)
            goto INSN_18269B257
        endif

		if (relocate_CombatArea_FindPosAuthoring == 0)
            goto INSN_18269BFFF
        endif

		INSN_18269B257:
		local24[0] = relocate_CombatArea_FindPosAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_18269B2BD
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_18269C01F
        endif

		INSN_18269B2BD:
		local24[1] = findPathToPositionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18269B310
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18269C03F
        endif

		INSN_18269B310:
		local13[1] = sequenceAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local33 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_18269B38B
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_18269C05F
        endif

		INSN_18269B38B:
		local33[0] = copyFloat3Authoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring3 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring3..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring3 == 0)
            goto INSN_18269B3F1
        endif

		if (findPathToPositionAuthoring3 == 0)
            goto INSN_18269C07F
        endif

		INSN_18269B3F1:
		local33[1] = findPathToPositionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local33) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_18269B444
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_18269C09F
        endif

		INSN_18269B444:
		local13[2] = sequenceAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local39 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_18269B4B8
        endif

		if (teleportAuthoring == 0)
            goto INSN_18269C0BF
        endif

		INSN_18269B4B8:
		local39[0] = teleportAuthoring
		ProjectM.Behaviours.FailerAuthoring failerAuthoring = new ProjectM.Behaviours.FailerAuthoring()

		failerAuthoring..ctor(local39) //(BehaviourTreeNodeAuthoring[] children)

		if (failerAuthoring == 0)
            goto INSN_18269B50B
        endif

		if (failerAuthoring == 0)
            goto INSN_18269C0DF
        endif

		INSN_18269B50B:
		local13[3] = failerAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local13) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18269B568
        endif

		if (selectorAuthoring == 0)
            goto INSN_18269C0FF
        endif

		INSN_18269B568:
		local12[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local46 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_18269B5DE
        endif

		if (followPathAuthoring == 0)
            goto INSN_18269C11F
        endif

		INSN_18269B5DE:
		local46[0] = followPathAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()

		if (delayAuthoring == 0)
            goto INSN_18269B63E
        endif

		if (delayAuthoring == 0)
            goto INSN_18269C13F
        endif

		INSN_18269B63E:
		local46[1] = delayAuthoring
		ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring relocate_ShouldEarlyOutAuthoring = new ProjectM.Behaviours.Relocate_ShouldEarlyOutAuthoring()

		relocate_ShouldEarlyOutAuthoring..ctor()

		if (relocate_ShouldEarlyOutAuthoring == 0)
            goto INSN_18269B6A7
        endif

		if (relocate_ShouldEarlyOutAuthoring == 0)
            goto INSN_18269C15F
        endif

		INSN_18269B6A7:
		local46[2] = relocate_ShouldEarlyOutAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local55 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Int_EqualsInstantAuthoring int_EqualsInstantAuthoring2 = new ProjectM.Behaviours.Int_EqualsInstantAuthoring()
		System.Int32 1 = 1

		int_EqualsInstantAuthoring2..ctor("GenericCombatMovementExitReason", 1) //(String register, Int32 value)

		if (int_EqualsInstantAuthoring2 == 0)
            goto INSN_18269B71F
        endif

		if (int_EqualsInstantAuthoring2 == 0)
            goto INSN_18269C17F
        endif

		INSN_18269B71F:
		local55[0] = int_EqualsInstantAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local58 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local59 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.RelocationData_CombatArea combatAreaData = relocationSettings.CombatAreaData
		System.Single single = combatAreaData.RecalculationFrequencyMinMax.y
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()

		if (delayAuthoring2 == 0)
            goto INSN_18269B7BE
        endif

		if (delayAuthoring2 == 0)
            goto INSN_18269C19F
        endif

		INSN_18269B7BE:
		local59[0] = delayAuthoring2
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269B81C
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269C1BF
        endif

		INSN_18269B81C:
		local59[1] = entityPositionToBlackboardAuthoring

		System.Single combatAreaRelocationDistance2 = relocationSettings.CombatAreaRelocationDistance
		single = combatAreaRelocationDistance2
		ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring relocate_CombatArea_FindPosAuthoring2 = new ProjectM.Behaviours.Relocate_CombatArea_FindPosAuthoring()

		relocate_CombatArea_FindPosAuthoring2..ctor(single, 45, "IdleDisruptedPos", local72, local71) //(Single combatAreaDistance, Single minAngle, String homePosRegister, String targetEntityRegister, String outRegister)

		if (relocate_CombatArea_FindPosAuthoring2 == 0)
            goto INSN_18269B8A9
        endif

		if (relocate_CombatArea_FindPosAuthoring2 == 0)
            goto INSN_18269C1DF
        endif

		INSN_18269B8A9:
		local59[2] = relocate_CombatArea_FindPosAuthoring2
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring4 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring4..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring4 == 0)
            goto INSN_18269B913
        endif

		if (findPathToPositionAuthoring4 == 0)
            goto INSN_18269C1FF
        endif

		INSN_18269B913:
		local59[3] = findPathToPositionAuthoring4
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_18269B96A
        endif

		if (pullPathAuthoring == 0)
            goto INSN_18269C21F
        endif

		INSN_18269B96A:
		local59[4] = pullPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local59) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_18269B9C6
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_18269C23F
        endif

		INSN_18269B9C6:
		local58[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local58) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18269BA1E
        endif

		if (repeaterAuthoring == 0)
            goto INSN_18269C25F
        endif

		INSN_18269BA1E:
		local55[1] = repeaterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local55) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_18269BA72
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_18269C27F
        endif

		INSN_18269BA72:
		local46[3] = sequenceAuthoring5
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local83 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Int_EqualsInstantAuthoring int_EqualsInstantAuthoring3 = new ProjectM.Behaviours.Int_EqualsInstantAuthoring()
		ulong local86 = 0

		int_EqualsInstantAuthoring3..ctor("GenericCombatMovementExitReason", local86) //(String register, Int32 value)

		if (int_EqualsInstantAuthoring3 == 0)
            goto INSN_18269BAE9
        endif

		if (int_EqualsInstantAuthoring3 == 0)
            goto INSN_18269C29F
        endif

		INSN_18269BAE9:
		local83[0] = int_EqualsInstantAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local87 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local88 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		System.Single combatAreaRelocationDistance3 = relocationSettings.CombatAreaRelocationDistance
		single = combatAreaRelocationDistance3
		ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring shouldCombatAreaRelocateInstantAuthoring = new ProjectM.Behaviours.ShouldCombatAreaRelocateInstantAuthoring()

		shouldCombatAreaRelocateInstantAuthoring..ctor(single) //(Single combatAreaRelocateDistance)

		if (shouldCombatAreaRelocateInstantAuthoring == 0)
            goto INSN_18269BB7B
        endif

		if (shouldCombatAreaRelocateInstantAuthoring == 0)
            goto INSN_18269C2BF
        endif

		INSN_18269BB7B:
		local88[0] = shouldCombatAreaRelocateInstantAuthoring
		ProjectM.Behaviours.Int_SetAuthoring int_SetAuthoring = new ProjectM.Behaviours.Int_SetAuthoring()
		System.Int32 1 = 1

		int_SetAuthoring..ctor(1, "GenericCombatMovementExitReason") //(Int32 value, String register)

		if (int_SetAuthoring == 0)
            goto INSN_18269BBD6
        endif

		if (int_SetAuthoring == 0)
            goto INSN_18269C2DF
        endif

		INSN_18269BBD6:
		local88[1] = int_SetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18269BC3D
        endif

		if (transitionAuthoring == 0)
            goto INSN_18269C2FF
        endif

		INSN_18269BC3D:
		local88[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring6..ctor(local88) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring6 == 0)
            goto INSN_18269BC99
        endif

		if (sequenceAuthoring6 == 0)
            goto INSN_18269C31F
        endif

		INSN_18269BC99:
		local87[0] = sequenceAuthoring6
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local87) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18269BCF1
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18269C33F
        endif

		INSN_18269BCF1:
		local83[1] = repeaterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring7..ctor(local83) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring7 == 0)
            goto INSN_18269BD45
        endif

		if (sequenceAuthoring7 == 0)
            goto INSN_18269C35F
        endif

		INSN_18269BD45:
		local46[4] = sequenceAuthoring7
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local104 = 0
		System.Int32 1 = 1

		parallelAuthoring..ctor(local104, 1, local46) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_18269BDA5
        endif

		if (parallelAuthoring == 0)
            goto INSN_18269C37F
        endif

		INSN_18269BDA5:
		local12[1] = parallelAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_18269BE0F
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18269C39F
        endif

		INSN_18269BE0F:
		local12[2] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring8..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local110 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x40000, local110) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring == 0)
            goto INSN_18269BEB3
        endif

		if (isInStateInstantAuthoring == 0)
            goto INSN_18269C3BF
        endif

		INSN_18269BEB3:
		local110[0] = isInStateInstantAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.Combat(alertAllies, sequenceAuthoring8) //(Boolean alertAllies, BehaviourTreeNodeAuthoring combatLoop)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18269BEFB
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18269C3DF
        endif

		INSN_18269BEFB:
		local110[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring9 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring9..ctor(local110) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring9
		throw new System.IndexOutOfRangeException()

		INSN_18269BF7F:

		INSN_18269BF9F:

		INSN_18269BFBF:

		INSN_18269BFDF:

		INSN_18269BFFF:

		INSN_18269C01F:

		INSN_18269C03F:

		INSN_18269C05F:

		INSN_18269C07F:

		INSN_18269C09F:

		INSN_18269C0BF:

		INSN_18269C0DF:

		INSN_18269C0FF:

		INSN_18269C11F:

		INSN_18269C13F:

		INSN_18269C15F:

		INSN_18269C17F:

		INSN_18269C19F:

		INSN_18269C1BF:

		INSN_18269C1DF:

		INSN_18269C1FF:

		INSN_18269C21F:

		INSN_18269C23F:

		INSN_18269C25F:

		INSN_18269C27F:

		INSN_18269C29F:

		INSN_18269C2BF:

		INSN_18269C2DF:

		INSN_18269C2FF:

		INSN_18269C31F:

		INSN_18269C33F:

		INSN_18269C35F:

		INSN_18269C37F:

		INSN_18269C39F:

		INSN_18269C3BF:

		INSN_18269C3DF:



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
                goto INSN_182699815
            endif
		endif
        
		local4[0] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ulong local8 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.CheckInitialTransitionFromCombatConditions()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18269967B
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182699835
        endif

		INSN_18269967B:
		local7[0] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]

		if (combatLoop == 0)
            goto INSN_1826996CE
        endif

		if (local10 == 0)
            goto INSN_182699855
        endif

		INSN_1826996CE:
		local10[0] = combatLoop
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local10) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182699726
        endif

		if (repeaterAuthoring == 0)
            goto INSN_182699875
        endif

		INSN_182699726:
		local7[1] = repeaterAuthoring

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18269975C
        endif

		if (repeaterAuthoring == 0)
            goto INSN_182699895
        endif

		INSN_18269975C:
		local7[2] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor()

		if (parallelAuthoring == 0)
            goto INSN_1826997BE
        endif

		if (parallelAuthoring == 0)
            goto INSN_1826998B5
        endif

		INSN_1826997BE:
		local4[1] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182699815:

		INSN_182699835:

		INSN_182699855:

		INSN_182699875:

		INSN_182699895:

		INSN_1826998B5:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring GenericReturnBehaviour()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local0 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 64 = 64

		isInStateInstantAuthoring..ctor(64, local0) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1826A1965
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 3 = 3

		setMoveSpeedAuthoring..ctor(3) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1826A1471
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1826A1985
        endif

		INSN_1826A1471:
		local0[1] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local5 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.CopyFloat3Authoring copyFloat3Authoring = new ProjectM.Behaviours.CopyFloat3Authoring()

		copyFloat3Authoring..ctor("IdleDisruptedPos", "TargetPos") //(String inRegister, String outRegister)

		if (copyFloat3Authoring == 0)
            goto INSN_1826A1528
        endif

		if (copyFloat3Authoring == 0)
            goto INSN_1826A19A5
        endif

		INSN_1826A1528:
		local8[0] = copyFloat3Authoring
		System.Int32 -1 = 4294967295

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.PathToTargetPosition(5, -1) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A1576
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A19C5
        endif

		INSN_1826A1576:
		local8[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local8) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1826A15D3
        endif

		if (sequenceAuthoring == 0)
            goto INSN_1826A19E5
        endif

		INSN_1826A15D3:
		local7[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("TargetPos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1826A1647
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1826A1A05
        endif

		INSN_1826A1647:
		local15[0] = spawnPositionToBlackboardAuthoring
		System.Int32 -1 = 4294967295

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.BehaviourTreeShared.PathToTargetPosition(5, -1) //(Single recalculationFrequency, Int32 maxExpansionsOverride)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1826A1695
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1826A1A25
        endif

		INSN_1826A1695:
		local15[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_1826A16E9
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_1826A1A45
        endif

		INSN_1826A16E9:
		local7[1] = sequenceAuthoring2
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("IdleDisruptedPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_1826A1740
        endif

		if (teleportAuthoring == 0)
            goto INSN_1826A1A65
        endif

		INSN_1826A1740:
		local7[2] = teleportAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_1826A179C
        endif

		if (selectorAuthoring == 0)
            goto INSN_1826A1A85
        endif

		INSN_1826A179C:
		local6[0] = selectorAuthoring
		ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		clearAggroAuthoring..ctor()

		if (clearAggroAuthoring == 0)
            goto INSN_1826A17EB
        endif

		if (clearAggroAuthoring == 0)
            goto INSN_1826A1AA5
        endif

		INSN_1826A17EB:
		local6[1] = clearAggroAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1826A1851
        endif

		if (transitionAuthoring == 0)
            goto INSN_1826A1AC5
        endif

		INSN_1826A1851:
		local6[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_1826A18AD
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_1826A1AE5
        endif

		INSN_1826A18AD:
		local5[0] = sequenceAuthoring3
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local5) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_1826A190F
        endif

		if (parallelAuthoring == 0)
            goto INSN_1826A1B05
        endif

		INSN_1826A190F:
		local0[2] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring4
		throw new System.NullReferenceException()

		INSN_1826A1965:

		INSN_1826A1985:

		INSN_1826A19A5:

		INSN_1826A19C5:

		INSN_1826A19E5:

		INSN_1826A1A05:

		INSN_1826A1A25:

		INSN_1826A1A45:

		INSN_1826A1A65:

		INSN_1826A1A85:

		INSN_1826A1AA5:

		INSN_1826A1AC5:

		INSN_1826A1AE5:

		INSN_1826A1B05:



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
                goto INSN_18269F00F
            endif
		endif
        
		local4[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_18269C735
        endif

		if (pullPathAuthoring == 0)
            goto INSN_18269F02F
        endif

		INSN_18269C735:
		local4[1] = pullPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18269C791
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18269F04F
        endif

		INSN_18269C791:
		local3[0] = sequenceAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_18269C805
        endif

		if (teleportAuthoring == 0)
            goto INSN_18269F06F
        endif

		INSN_18269C805:
		local11[0] = teleportAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18269C86C
        endif

		if (transitionAuthoring == 0)
            goto INSN_18269F08F
        endif

		INSN_18269C86C:
		local11[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_18269C8BF
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_18269F0AF
        endif

		INSN_18269C8BF:
		local3[1] = sequenceAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local20 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", -1) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_18269C989
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_18269F0CF
        endif

		INSN_18269C989:
		local22[0] = findPathToPositionAuthoring2
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_18269C9E0
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_18269F0EF
        endif

		INSN_18269C9E0:
		local22[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_18269CA3C
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_18269F10F
        endif

		INSN_18269CA3C:
		local21[0] = sequenceAuthoring3
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local28 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.PatrolTeleportAuthoring patrolTeleportAuthoring = new ProjectM.Behaviours.PatrolTeleportAuthoring()

		patrolTeleportAuthoring..ctor("TargetPos") //(String positionRegister)

		if (patrolTeleportAuthoring == 0)
            goto INSN_18269CAB0
        endif

		if (patrolTeleportAuthoring == 0)
            goto INSN_18269F12F
        endif

		INSN_18269CAB0:
		local28[0] = patrolTeleportAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_18269CB17
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18269F14F
        endif

		INSN_18269CB17:
		local28[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local28) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_18269CB6A
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_18269F16F
        endif

		INSN_18269CB6A:
		local21[1] = sequenceAuthoring4
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local35 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local36 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(1, 1) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_18269CBF6
        endif

		if (delayAuthoring == 0)
            goto INSN_18269F18F
        endif

		INSN_18269CBF6:
		local36[0] = delayAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local36) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_18269CC52
        endif

		if (inverterAuthoring == 0)
            goto INSN_18269F1AF
        endif

		INSN_18269CC52:
		local35[0] = inverterAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local35) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_18269CCA5
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_18269F1CF
        endif

		INSN_18269CCA5:
		local21[2] = sequenceAuthoring5
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local21) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_18269CD01
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_18269F1EF
        endif

		INSN_18269CD01:
		local20[0] = selectorAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		ulong local47 = 0

		repeaterAuthoring..ctor(local47, local20) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local48 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring trySetEntityToFollowTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToFollowTargetAuthoring()

		trySetEntityToFollowTargetAuthoring..ctor("TargetEntity") //(String outRegister)

		if (trySetEntityToFollowTargetAuthoring == 0)
            goto INSN_18269CD96
        endif

		if (trySetEntityToFollowTargetAuthoring == 0)
            goto INSN_18269F20F
        endif

		INSN_18269CD96:
		local48[0] = trySetEntityToFollowTargetAuthoring
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetEntityPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269CDF4
        endif

		if (entityPositionToBlackboardAuthoring == 0)
            goto INSN_18269F22F
        endif

		INSN_18269CDF4:
		local48[1] = entityPositionToBlackboardAuthoring
		ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring followOffsetToBlackboardAuthoring = new ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring()

		followOffsetToBlackboardAuthoring..ctor("FollowOffset") //(String outRegister)

		if (followOffsetToBlackboardAuthoring == 0)
            goto INSN_18269CE4B
        endif

		if (followOffsetToBlackboardAuthoring == 0)
            goto INSN_18269F24F
        endif

		INSN_18269CE4B:
		local48[2] = followOffsetToBlackboardAuthoring
		ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring mapCollisionRadiusToBlackboardAuthoring = new ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring()

		mapCollisionRadiusToBlackboardAuthoring..ctor("MapCollisionRadius") //(String outRegister)

		if (mapCollisionRadiusToBlackboardAuthoring == 0)
            goto INSN_18269CEA2
        endif

		if (mapCollisionRadiusToBlackboardAuthoring == 0)
            goto INSN_18269F26F
        endif

		INSN_18269CEA2:
		local48[3] = mapCollisionRadiusToBlackboardAuthoring
		ProjectM.Behaviours.Float3_AddAuthoring float3_AddAuthoring = new ProjectM.Behaviours.Float3_AddAuthoring()

		float3_AddAuthoring..ctor("TargetEntityPos", "FollowOffset", "TargetPos") //(String in0Register, String in1Register, String resultRegister)

		if (float3_AddAuthoring == 0)
            goto INSN_18269CF09
        endif

		if (float3_AddAuthoring == 0)
            goto INSN_18269F28F
        endif

		INSN_18269CF09:
		local48[4] = float3_AddAuthoring
		ProjectM.Behaviours.TryFindFirstWalkableAuthoring tryFindFirstWalkableAuthoring = new ProjectM.Behaviours.TryFindFirstWalkableAuthoring()

		tryFindFirstWalkableAuthoring..ctor("TargetEntityPos", "TargetPos", "MapCollisionRadius", local59) //(String startRegister, String endRegister, String mapCollisionRadiusRegister, String outRegister)

		if (tryFindFirstWalkableAuthoring == 0)
            goto INSN_18269CF75
        endif

		if (tryFindFirstWalkableAuthoring == 0)
            goto INSN_18269F2AF
        endif

		INSN_18269CF75:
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
            goto INSN_18269D05F
        endif

		if (trySetEntityToFollowTargetAuthoring2 == 0)
            goto INSN_18269F2CF
        endif

		INSN_18269D05F:
		local66[0] = trySetEntityToFollowTargetAuthoring2
		ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		entityPositionToBlackboardAuthoring2..ctor("TargetEntity", "TargetEntityPos") //(String inRegister, String outRegister)

		if (entityPositionToBlackboardAuthoring2 == 0)
            goto INSN_18269D0BD
        endif

		if (entityPositionToBlackboardAuthoring2 == 0)
            goto INSN_18269F2EF
        endif

		INSN_18269D0BD:
		local66[1] = entityPositionToBlackboardAuthoring2
		ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring followOffsetToBlackboardAuthoring2 = new ProjectM.Behaviours.FollowOffsetToBlackboardAuthoring()

		followOffsetToBlackboardAuthoring2..ctor("FollowOffset") //(String outRegister)

		if (followOffsetToBlackboardAuthoring2 == 0)
            goto INSN_18269D114
        endif

		if (followOffsetToBlackboardAuthoring2 == 0)
            goto INSN_18269F30F
        endif

		INSN_18269D114:
		local66[2] = followOffsetToBlackboardAuthoring2
		ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring mapCollisionRadiusToBlackboardAuthoring2 = new ProjectM.Behaviours.MapCollisionRadiusToBlackboardAuthoring()

		mapCollisionRadiusToBlackboardAuthoring2..ctor("MapCollisionRadius") //(String outRegister)

		if (mapCollisionRadiusToBlackboardAuthoring2 == 0)
            goto INSN_18269D16B
        endif

		if (mapCollisionRadiusToBlackboardAuthoring2 == 0)
            goto INSN_18269F32F
        endif

		INSN_18269D16B:
		local66[3] = mapCollisionRadiusToBlackboardAuthoring2
		ProjectM.Behaviours.Float3_AddAuthoring float3_AddAuthoring2 = new ProjectM.Behaviours.Float3_AddAuthoring()

		float3_AddAuthoring2..ctor("TargetEntityPos", "FollowOffset", "TargetPos") //(String in0Register, String in1Register, String resultRegister)

		if (float3_AddAuthoring2 == 0)
            goto INSN_18269D1D2
        endif

		if (float3_AddAuthoring2 == 0)
            goto INSN_18269F34F
        endif

		INSN_18269D1D2:
		local66[4] = float3_AddAuthoring2
		ProjectM.Behaviours.TryFindFirstWalkableAuthoring tryFindFirstWalkableAuthoring2 = new ProjectM.Behaviours.TryFindFirstWalkableAuthoring()

		tryFindFirstWalkableAuthoring2..ctor("TargetEntityPos", "TargetPos", "MapCollisionRadius", local77) //(String startRegister, String endRegister, String mapCollisionRadiusRegister, String outRegister)

		if (tryFindFirstWalkableAuthoring2 == 0)
            goto INSN_18269D23E
        endif

		if (tryFindFirstWalkableAuthoring2 == 0)
            goto INSN_18269F36F
        endif

		INSN_18269D23E:
		local66[5] = tryFindFirstWalkableAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring7..ctor(local66) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring7 == 0)
            goto INSN_18269D29A
        endif

		if (sequenceAuthoring7 == 0)
            goto INSN_18269F38F
        endif

		INSN_18269D29A:
		local65[0] = sequenceAuthoring7
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 64 = 64

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_18269D300
        endif

		if (transitionAuthoring3 == 0)
            goto INSN_18269F3AF
        endif

		INSN_18269D300:
		local65[1] = transitionAuthoring3
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring3..ctor(local65) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring3 == 0)
            goto INSN_18269D35C
        endif

		if (selectorAuthoring3 == 0)
            goto INSN_18269F3CF
        endif

		INSN_18269D35C:
		local64[0] = selectorAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local64) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_18269D3BC
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18269F3EF
        endif

		INSN_18269D3BC:
		local63[0] = repeaterAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local86 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local87 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local88 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local89 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring entityVelocityToBlackboardAuthoring = new ProjectM.Behaviours.EntityVelocityToBlackboardAuthoring()

		entityVelocityToBlackboardAuthoring..ctor("TargetEntity", "TargetEntityVelocity") //(String entityRegister, String outRegister)

		if (entityVelocityToBlackboardAuthoring == 0)
            goto INSN_18269D473
        endif

		if (entityVelocityToBlackboardAuthoring == 0)
            goto INSN_18269F40F
        endif

		INSN_18269D473:
		local89[0] = entityVelocityToBlackboardAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("SubjectPosition") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_18269D4CA
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_18269F42F
        endif

		INSN_18269D4CA:
		local89[1] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local94 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local95 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring float3_LengthSqToBlackboardAuthoring = new ProjectM.Behaviours.Float3_LengthSqToBlackboardAuthoring()

		float3_LengthSqToBlackboardAuthoring..ctor("TargetEntityVelocity", "TargetEntityVelocityLengthSq") //(String inRegister, String outRegister)

		if (float3_LengthSqToBlackboardAuthoring == 0)
            goto INSN_18269D559
        endif

		if (float3_LengthSqToBlackboardAuthoring == 0)
            goto INSN_18269F44F
        endif

		INSN_18269D559:
		local95[0] = float3_LengthSqToBlackboardAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local98 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.Float_GreaterThanInstantAuthoring float_GreaterThanInstantAuthoring = new ProjectM.Behaviours.Float_GreaterThanInstantAuthoring()
		ulong local101 = 0

		float_GreaterThanInstantAuthoring..ctor(local101, "TargetEntityVelocityLengthSq") //(Single value, String register)

		if (float_GreaterThanInstantAuthoring == 0)
            goto INSN_18269D5D0
        endif

		if (float_GreaterThanInstantAuthoring == 0)
            goto INSN_18269F46F
        endif

		INSN_18269D5D0:
		local98[0] = float_GreaterThanInstantAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local98) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_18269D624
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_18269F48F
        endif

		INSN_18269D624:
		local95[1] = inverterAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring8..ctor(local95) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring8 == 0)
            goto INSN_18269D680
        endif

		if (sequenceAuthoring8 == 0)
            goto INSN_18269F4AF
        endif

		INSN_18269D680:
		local94[0] = sequenceAuthoring8
		ProjectM.Behaviours.IsBehindInstantAuthoring isBehindInstantAuthoring = new ProjectM.Behaviours.IsBehindInstantAuthoring()
		ulong local107 = 0

		isBehindInstantAuthoring..ctor("SubjectPosition", "TargetEntityPos", "TargetEntityVelocity") //(String position0Register, String position1Register, String direction1Register)

		if (isBehindInstantAuthoring == 0)
            goto INSN_18269D6E9
        endif

		if (isBehindInstantAuthoring == 0)
            goto INSN_18269F4CF
        endif

		INSN_18269D6E9:
		local94[1] = isBehindInstantAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring4 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring4..ctor(local94) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring4 == 0)
            goto INSN_18269D73C
        endif

		if (selectorAuthoring4 == 0)
            goto INSN_18269F4EF
        endif

		INSN_18269D73C:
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
                goto INSN_1826A11F5
            endif
		endif
        
		local0[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local3 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local4 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring trySetEntityToPrisonCellAuthoring = new ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring()

		trySetEntityToPrisonCellAuthoring..ctor("PrisonCellEntity") //(String outRegister)

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_1826A0FDB
        endif

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_1826A1215
        endif

		INSN_1826A0FDB:
		local4[0] = trySetEntityToPrisonCellAuthoring
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring..ctor(local4) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring == 0)
            goto INSN_1826A1038
        endif

		if (inverterAuthoring == 0)
            goto INSN_1826A1235
        endif

		INSN_1826A1038:
		local3[0] = inverterAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		ulong local11 = 0

		repeaterAuthoring..ctor(local11, local3) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_1826A108D
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1826A1255
        endif

		INSN_1826A108D:
		local0[1] = repeaterAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_1826A10E4
        endif

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_1826A1275
        endif

		INSN_1826A10E4:
		local0[2] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_1826A113B
        endif

		if (currentPositionToBlackboardAuthoring2 == 0)
            goto INSN_1826A1295
        endif

		INSN_1826A113B:
		local0[3] = currentPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1826A11A1
        endif

		if (transitionAuthoring == 0)
            goto INSN_1826A12B5
        endif

		INSN_1826A11A1:
		local0[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1826A11F5:

		INSN_1826A1215:

		INSN_1826A1235:

		INSN_1826A1255:

		INSN_1826A1275:

		INSN_1826A1295:

		INSN_1826A12B5:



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
                    goto INSN_182699B0C
                endif
		    endif
            
		    local2[0] = alertAlliesAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(0.5, 0.5) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_182699A41
            endif

		    if (delayAuthoring == 0)
                goto INSN_182699B2C
            endif

		    INSN_182699A41:
		    local2[1] = delayAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_182699A9D
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_182699B4C
            endif

		    INSN_182699A9D:
		    local1[0] = sequenceAuthoring
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local1) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		    return repeaterAuthoring
		endif
        
		ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		succeedAuthoring..ctor()
		return succeedAuthoring

		INSN_182699B0C:

		INSN_182699B2C:

		INSN_182699B4C:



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
                    goto INSN_1826A288A
                endif
		    endif
            
		    local7[0] = hasFollowTargetInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		    isInStateInstantAuthoring..ctor(256, local10) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1826A1DAC
            endif

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1826A28AA
            endif

		    INSN_1826A1DAC:
		    local10[0] = isInStateInstantAuthoring
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_1826A1DFF
            endif

		    if (inverterAuthoring == 0)
                goto INSN_1826A28CA
            endif

		    INSN_1826A1DFF:
		    local7[1] = inverterAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local16 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.IsInFollowModeInstantAuthoring isInFollowModeInstantAuthoring = new ProjectM.Behaviours.IsInFollowModeInstantAuthoring()
		    ulong local19 = 0

		    isInFollowModeInstantAuthoring..ctor(local19) //(FollowMode mode)

		    if (isInFollowModeInstantAuthoring == 0)
                goto INSN_1826A1E82
            endif

		    if (isInFollowModeInstantAuthoring == 0)
                goto INSN_1826A28EA
            endif

		    INSN_1826A1E82:
		    local16[0] = isInFollowModeInstantAuthoring
		    ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring = new ProjectM.Behaviours.ClearAggroAuthoring()

		    clearAggroAuthoring..ctor()

		    if (clearAggroAuthoring == 0)
                goto INSN_1826A1ED1
            endif

		    if (clearAggroAuthoring == 0)
                goto INSN_1826A290A
            endif

		    INSN_1826A1ED1:
		    local16[1] = clearAggroAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring..ctor()

		    if (transitionAuthoring == 0)
                goto INSN_1826A1F38
            endif

		    if (transitionAuthoring == 0)
                goto INSN_1826A292A
            endif

		    INSN_1826A1F38:
		    local16[2] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local16) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_1826A1F94
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_1826A294A
            endif

		    INSN_1826A1F94:
		    local15[0] = sequenceAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local26 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		    ProjectM.Behaviours.IsInFollowModeInstantAuthoring isInFollowModeInstantAuthoring2 = new ProjectM.Behaviours.IsInFollowModeInstantAuthoring()
		    System.Int32 1 = 1

		    isInFollowModeInstantAuthoring2..ctor(1) //(FollowMode mode)

		    if (isInFollowModeInstantAuthoring2 == 0)
                goto INSN_1826A2006
            endif

		    if (isInFollowModeInstantAuthoring2 == 0)
                goto INSN_1826A296A
            endif

		    INSN_1826A2006:
		    local26[0] = isInFollowModeInstantAuthoring2
		    ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring2 = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		    System.Int32 2 = 2

		    isInStateInstantAuthoring2..ctor()

		    if (isInStateInstantAuthoring2 == 0)
                goto INSN_1826A206C
            endif

		    if (isInStateInstantAuthoring2 == 0)
                goto INSN_1826A298A
            endif

		    INSN_1826A206C:
		    local26[1] = isInStateInstantAuthoring2
		    ProjectM.Behaviours.ClearAggroAuthoring clearAggroAuthoring2 = new ProjectM.Behaviours.ClearAggroAuthoring()

		    clearAggroAuthoring2..ctor()

		    if (clearAggroAuthoring2 == 0)
                goto INSN_1826A20BB
            endif

		    if (clearAggroAuthoring2 == 0)
                goto INSN_1826A29AA
            endif

		    INSN_1826A20BB:
		    local26[2] = clearAggroAuthoring2
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		    transitionAuthoring2..ctor()

		    if (transitionAuthoring2 == 0)
                goto INSN_1826A2122
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_1826A29CA
            endif

		    INSN_1826A2122:
		    local26[3] = transitionAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local26) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_1826A2175
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_1826A29EA
            endif

		    INSN_1826A2175:
		    local15[1] = sequenceAuthoring2
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_1826A21C9
            endif

		    if (selectorAuthoring == 0)
                goto INSN_1826A2A0A
            endif

		    INSN_1826A21C9:
		    local7[2] = selectorAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local7) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring3 == 0)
                goto INSN_1826A2226
            endif

		    if (sequenceAuthoring3 == 0)
                goto INSN_1826A2A2A
            endif

		    INSN_1826A2226:
		    local6[0] = sequenceAuthoring3
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local6) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		    System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children = parallelAuthoring._Children

		    _Children.Add(repeaterAuthoring) //(T item)
		endif
        

		if (implementsImprisonedState == False)
            goto INSN_1826A2532
        endif
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local44 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local45 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring trySetEntityToPrisonCellAuthoring = new ProjectM.Behaviours.TrySetEntityToPrisonCellAuthoring()

		trySetEntityToPrisonCellAuthoring..ctor("PrisonCellEntity") //(String outRegister)

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_1826A231C
        endif

		if (trySetEntityToPrisonCellAuthoring == 0)
            goto INSN_1826A2A4A
        endif

		INSN_1826A231C:
		local45[0] = trySetEntityToPrisonCellAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local48 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring3 = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring3..ctor(0x800, local48) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring3 == 0)
            goto INSN_1826A23A0
        endif

		if (isInStateInstantAuthoring3 == 0)
            goto INSN_1826A2A6A
        endif

		INSN_1826A23A0:
		local48[0] = isInStateInstantAuthoring3
		ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		inverterAuthoring2..ctor(local48) //(BehaviourTreeNodeAuthoring[] children)

		if (inverterAuthoring2 == 0)
            goto INSN_1826A23F4
        endif

		if (inverterAuthoring2 == 0)
            goto INSN_1826A2A8A
        endif

		INSN_1826A23F4:
		local45[1] = inverterAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring3..ctor()

		if (transitionAuthoring3 == 0)
            goto INSN_1826A245B
        endif

		if (transitionAuthoring3 == 0)
            goto INSN_1826A2AAA
        endif

		INSN_1826A245B:
		local45[2] = transitionAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local45) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring4 == 0)
            goto INSN_1826A24B7
        endif

		if (sequenceAuthoring4 == 0)
            goto INSN_1826A2ACA
        endif

		INSN_1826A24B7:
		local44[0] = sequenceAuthoring4
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local44) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children2 = parallelAuthoring._Children

		_Children2.Add(repeaterAuthoring2) //(T item)

		INSN_1826A2532:

		[instruction error - managed method being called is null]

		if (repeaterAuthoring2 != 0)
            goto INSN_1826A2811
        endif
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local61 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local62 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.EvaluateCastOptionsAuthoring evaluateCastOptionsAuthoring = new ProjectM.Behaviours.EvaluateCastOptionsAuthoring()

		evaluateCastOptionsAuthoring..ctor()

		if (evaluateCastOptionsAuthoring == 0)
            goto INSN_1826A25E6
        endif

		if (evaluateCastOptionsAuthoring == 0)
            goto INSN_1826A2AEA
        endif

		INSN_1826A25E6:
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
            goto INSN_1826A2B0A
        endif
		local67[0] = attackEntityCastOptionAuthoring
		ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		succeederAuthoring..ctor(local67) //(BehaviourTreeNodeAuthoring[] children)

		if (succeederAuthoring == 0)
            goto INSN_1826A273A
        endif

		if (succeederAuthoring == 0)
            goto INSN_1826A2B2A
        endif

		INSN_1826A273A:
		local62[1] = succeederAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring5..ctor(local62) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring5 == 0)
            goto INSN_1826A2796
        endif

		if (sequenceAuthoring5 == 0)
            goto INSN_1826A2B4A
        endif

		INSN_1826A2796:
		local61[0] = sequenceAuthoring5
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring3..ctor(1, local61) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children3 = parallelAuthoring._Children

		_Children3.Add(repeaterAuthoring3) //(T item)

		INSN_1826A2811:
		System.Collections.Generic.List`1<ProjectM.Behaviours.BehaviourTreeNodeAuthoring> _Children4 = parallelAuthoring._Children

		if ( == 0)
            goto INSN_1826A2866
        endif
		return parallelAuthoring

		INSN_1826A2866:
		ProjectM.Behaviours.SucceedAuthoring succeedAuthoring = new ProjectM.Behaviours.SucceedAuthoring()

		succeedAuthoring..ctor()
		throw new System.NullReferenceException()

		INSN_1826A288A:

		INSN_1826A28AA:

		INSN_1826A28CA:

		INSN_1826A28EA:

		INSN_1826A290A:

		INSN_1826A292A:

		INSN_1826A294A:

		INSN_1826A296A:

		INSN_1826A298A:

		INSN_1826A29AA:

		INSN_1826A29CA:

		INSN_1826A29EA:

		INSN_1826A2A0A:

		INSN_1826A2A2A:

		INSN_1826A2A4A:

		INSN_1826A2A6A:

		INSN_1826A2A8A:

		INSN_1826A2AAA:

		INSN_1826A2ACA:

		INSN_1826A2AEA:

		INSN_1826A2B0A:

		INSN_1826A2B2A:

		INSN_1826A2B4A:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring WithGlobalLogic(ProjectM.Behaviours.BehaviourTreeNodeAuthoring localLogic, ProjectM.PrefabGUID castOptionPrefabGuid, System.Boolean implementsFollowState, System.Boolean implementsImprisonedState, System.Boolean forceAimInMoveDirection)
		System.Int32 local5 = castOptionPrefabGuid.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]

		if (localLogic != 0)

		    if (local8 == 0)
                goto INSN_1826A6EB2
            endif
		endif
        
		local8[0] = localLogic
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local8) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_1826A6D9E
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1826A6ED2
        endif

		INSN_1826A6D9E:
		local7[0] = repeaterAuthoring
		ulong local11 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.BehaviourTreeShared.GlobalLogic()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A6DF3
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1826A6EF2
        endif

		INSN_1826A6DF3:
		local7[1] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(1, 1, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_1826A6E55
        endif

		if (parallelAuthoring == 0)
            goto INSN_1826A6F12
        endif

		INSN_1826A6E55:
		local6[0] = parallelAuthoring
		ProjectM.Behaviours.RootAuthoring rootAuthoring = new ProjectM.Behaviours.RootAuthoring()

		rootAuthoring..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)
		return rootAuthoring
		throw new System.NullReferenceException()

		INSN_1826A6EB2:

		INSN_1826A6ED2:

		INSN_1826A6EF2:

		INSN_1826A6F12:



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
                        goto INSN_1826A6A6D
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
                        goto INSN_1826A6A8D
                    endif
		        endif
                
		        local10[0] = delayAuthoring
		        ProjectM.Behaviours.HealthChangePercentageAuthoring healthChangePercentageAuthoring = new ProjectM.Behaviours.HealthChangePercentageAuthoring()

		        healthChangePercentageAuthoring..ctor(regenerateHealthPercentage) //(Single amount)

		        if (healthChangePercentageAuthoring == 0)
                    goto INSN_1826A6894
                endif

		        if (healthChangePercentageAuthoring == 0)
                    goto INSN_1826A6AAD
                endif

		        INSN_1826A6894:
		        local10[1] = healthChangePercentageAuthoring
		        ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		        sequenceAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		        if (sequenceAuthoring == 0)
                    goto INSN_1826A68F0
                endif

		        if (sequenceAuthoring == 0)
                    goto INSN_1826A6ACD
                endif

		        INSN_1826A68F0:
		    else
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		        ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		        ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()
		        regenerateHealthPercentage = regenerateHealthFrequency

		        delayAuthoring2..ctor(regenerateHealthPercentage, regenerateHealthFrequency) //(Single minTime, Single maxTime)

		        if (delayAuthoring2 != 0)

		            if (delayAuthoring2 == 0)
                        goto INSN_1826A6AED
                    endif
		        endif
                
		        local18[0] = delayAuthoring2
		        ProjectM.Behaviours.HealthChangeAbsoluteAuthoring healthChangeAbsoluteAuthoring = new ProjectM.Behaviours.HealthChangeAbsoluteAuthoring()

		        healthChangeAbsoluteAuthoring..ctor(regenerateHealthAbsoluteValue) //(Int32 amount)

		        if (healthChangeAbsoluteAuthoring == 0)
                    goto INSN_1826A69B3
                endif

		        if (healthChangeAbsoluteAuthoring == 0)
                    goto INSN_1826A6B0D
                endif

		        INSN_1826A69B3:
		        local18[1] = healthChangeAbsoluteAuthoring
		        ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		        sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		        if (sequenceAuthoring2 == 0)
                    goto INSN_1826A6A0B
                endif

		        if (sequenceAuthoring2 == 0)
                    goto INSN_1826A6B2D
                endif

		        INSN_1826A6A0B:
		    endif
            
		    local17[0] = sequenceAuthoring2
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		endif
        
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)
		return repeaterAuthoring2
		throw new System.NullReferenceException()

		INSN_1826A6A6D:

		INSN_1826A6A8D:

		INSN_1826A6AAD:

		INSN_1826A6ACD:

		INSN_1826A6AED:

		INSN_1826A6B0D:

		INSN_1826A6B2D:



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
                goto INSN_18269946B
            endif
		endif
        
		local2[0] = healthPercentageLessThanInstantAuthoring
		ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()
		ulong local7 = 0

		isBusyMonitorAuthoring..ctor(local7) //(Boolean invert)

		if (isBusyMonitorAuthoring == 0)
            goto INSN_182699217
        endif

		if (isBusyMonitorAuthoring == 0)
            goto INSN_18269948B
        endif

		INSN_182699217:
		local2[1] = isBusyMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_18269927E
        endif

		if (transitionAuthoring == 0)
            goto INSN_1826994AB
        endif

		INSN_18269927E:
		local2[2] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1826992DA
        endif

		if (sequenceAuthoring == 0)
            goto INSN_1826994CB
        endif

		INSN_1826992DA:
		local1[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local1) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_18269933B
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1826994EB
        endif

		INSN_18269933B:
		local0[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local14 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring trySetEntityToPrimaryAggroTargetAuthoring = new ProjectM.Behaviours.TrySetEntityToPrimaryAggroTargetAuthoring()

		trySetEntityToPrimaryAggroTargetAuthoring..ctor("TargetEntity") //(String register)

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_1826993AF
        endif

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_18269950B
        endif

		INSN_1826993AF:
		local14[0] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local14) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_182699406
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_18269952B
        endif

		INSN_182699406:
		local0[1] = repeaterAuthoring2
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local21 = 0
		ulong local22 = 0

		parallelAuthoring..ctor(local22, local21, local0) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)
		return parallelAuthoring
		throw new System.NullReferenceException()

		INSN_18269946B:

		INSN_18269948B:

		INSN_1826994AB:

		INSN_1826994CB:

		INSN_1826994EB:

		INSN_18269950B:

		INSN_18269952B:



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
                    goto INSN_1826A5031
                endif
		    endif
            
		    local3[0] = isBlackboardEntityNullInstantAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local6 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring isBlackboardEntityNullMonitorAuthoring = new ProjectM.Behaviours.IsBlackboardEntityNullMonitorAuthoring()
		    ulong local10 = 0

		    isBlackboardEntityNullMonitorAuthoring..ctor("TargetEntity", local10) //(String inRegister, Boolean invert)

		    if (isBlackboardEntityNullMonitorAuthoring == 0)
                goto INSN_1826A2E21
            endif

		    if (isBlackboardEntityNullMonitorAuthoring == 0)
                goto INSN_1826A5051
            endif

		    INSN_1826A2E21:
		    local7[0] = isBlackboardEntityNullMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local11 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local12 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring deaggroReasonEqualsInstantAuthoring = new ProjectM.Behaviours.DeaggroReasonEqualsInstantAuthoring()
		    System.Int32 2 = 2

		    deaggroReasonEqualsInstantAuthoring..ctor(2) //(DeaggroReason value)

		    if (deaggroReasonEqualsInstantAuthoring == 0)
                goto INSN_1826A2EA7
            endif

		    if (deaggroReasonEqualsInstantAuthoring == 0)
                goto INSN_1826A5071
            endif

		    INSN_1826A2EA7:
		    local12[0] = deaggroReasonEqualsInstantAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring..ctor(noAggroReturnDelay, noAggroReturnDelay) //(Single minTime, Single maxTime)

		    if (delayAuthoring == 0)
                goto INSN_1826A2EFD
            endif

		    if (delayAuthoring == 0)
                goto INSN_1826A5091
            endif

		    INSN_1826A2EFD:
		    local12[1] = delayAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring..ctor(local12) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring == 0)
                goto INSN_1826A2F59
            endif

		    if (selectorAuthoring == 0)
                goto INSN_1826A50B1
            endif

		    INSN_1826A2F59:
		    local11[0] = selectorAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 64 = 64

		    transitionAuthoring..ctor()

		    if (transitionAuthoring == 0)
                goto INSN_1826A2FBF
            endif

		    if (transitionAuthoring == 0)
                goto INSN_1826A50D1
            endif

		    INSN_1826A2FBF:
		    local11[1] = transitionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring..ctor(local11) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring == 0)
                goto INSN_1826A3012
            endif

		    if (sequenceAuthoring == 0)
                goto INSN_1826A50F1
            endif

		    INSN_1826A3012:
		    local7[1] = sequenceAuthoring
		    ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		    ulong local24 = 0
		    ulong local25 = 0
		    System.Int32 2 = 2

		    parallelAuthoring..ctor(2, local25, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		    if (parallelAuthoring == 0)
                goto INSN_1826A3079
            endif

		    if (parallelAuthoring == 0)
                goto INSN_1826A5111
            endif

		    INSN_1826A3079:
		    local6[0] = parallelAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring2..ctor()

		    if (transitionAuthoring2 == 0)
                goto INSN_1826A30DF
            endif

		    if (transitionAuthoring2 == 0)
                goto INSN_1826A5131
            endif

		    INSN_1826A30DF:
		    local6[1] = transitionAuthoring2
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring2..ctor(local6) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring2 == 0)
                goto INSN_1826A3133
            endif

		    if (selectorAuthoring2 == 0)
                goto INSN_1826A5151
            endif

		    INSN_1826A3133:
		    local3[1] = selectorAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring2..ctor(local3) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring2 == 0)
                goto INSN_1826A3190
            endif

		    if (sequenceAuthoring2 == 0)
                goto INSN_1826A5171
            endif

		    INSN_1826A3190:
		    local2[0] = sequenceAuthoring2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local32 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		    ProjectM.Behaviours.IsBusyMonitorAuthoring isBusyMonitorAuthoring = new ProjectM.Behaviours.IsBusyMonitorAuthoring()

		    isBusyMonitorAuthoring..ctor(True) //(Boolean invert)

		    if (isBusyMonitorAuthoring == 0)
                goto INSN_1826A3201
            endif

		    if (isBusyMonitorAuthoring == 0)
                goto INSN_1826A5191
            endif

		    INSN_1826A3201:
		    local32[0] = isBusyMonitorAuthoring
		    ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring entityInPathfindingLineOfSightMonitorAuthoring = new ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitorAuthoring()
		    ulong local36 = 0

		    entityInPathfindingLineOfSightMonitorAuthoring..ctor(local36, "TargetEntity", True) //(Boolean ignoreSize, String entityRegister, Boolean invert)

		    if (entityInPathfindingLineOfSightMonitorAuthoring == 0)
                goto INSN_1826A325F
            endif

		    if (entityInPathfindingLineOfSightMonitorAuthoring == 0)
                goto INSN_1826A51B1
            endif

		    INSN_1826A325F:
		    local32[1] = entityInPathfindingLineOfSightMonitorAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local37 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		    elapsedTimeToBlackboardAuthoring..ctor("CombatPathfindingStartTime") //(String register)

		    if (elapsedTimeToBlackboardAuthoring == 0)
                goto INSN_1826A32D5
            endif

		    if (elapsedTimeToBlackboardAuthoring == 0)
                goto INSN_1826A51D1
            endif

		    INSN_1826A32D5:
		    local37[0] = elapsedTimeToBlackboardAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local40 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local41 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local42 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local43 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.EntityPositionToBlackboardAuthoring entityPositionToBlackboardAuthoring = new ProjectM.Behaviours.EntityPositionToBlackboardAuthoring()

		    entityPositionToBlackboardAuthoring..ctor("TargetEntity", "TargetPos") //(String inRegister, String outRegister)

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_1826A338E
            endif

		    if (entityPositionToBlackboardAuthoring == 0)
                goto INSN_1826A51F1
            endif

		    INSN_1826A338E:
		    local43[0] = entityPositionToBlackboardAuthoring
		    ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		    findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", 0x4B0) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_1826A33F3
            endif

		    if (findPathToPositionAuthoring == 0)
                goto INSN_1826A5211
            endif

		    INSN_1826A33F3:
		    local43[1] = findPathToPositionAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring3..ctor(local43) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring3 == 0)
                goto INSN_1826A344F
            endif

		    if (sequenceAuthoring3 == 0)
                goto INSN_1826A5231
            endif

		    INSN_1826A344F:
		    local42[0] = sequenceAuthoring3
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local49 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		    ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring removeEntityFromAggroListsAuthoring = new ProjectM.Behaviours.RemoveEntityFromAggroListsAuthoring()

		    removeEntityFromAggroListsAuthoring..ctor("TargetEntity") //(String entityRegister)

		    if (removeEntityFromAggroListsAuthoring == 0)
                goto INSN_1826A34C3
            endif

		    if (removeEntityFromAggroListsAuthoring == 0)
                goto INSN_1826A5251
            endif

		    INSN_1826A34C3:
		    local49[0] = removeEntityFromAggroListsAuthoring
		    ProjectM.Behaviours.ClearEntityAuthoring clearEntityAuthoring = new ProjectM.Behaviours.ClearEntityAuthoring()

		    clearEntityAuthoring..ctor("TargetEntity") //(String register)

		    if (clearEntityAuthoring == 0)
                goto INSN_1826A3519
            endif

		    if (clearEntityAuthoring == 0)
                goto INSN_1826A5271
            endif

		    INSN_1826A3519:
		    local49[1] = clearEntityAuthoring
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring3 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 8 = 8

		    transitionAuthoring3..ctor()

		    if (transitionAuthoring3 == 0)
                goto INSN_1826A357F
            endif

		    if (transitionAuthoring3 == 0)
                goto INSN_1826A5291
            endif

		    INSN_1826A357F:
		    local49[2] = transitionAuthoring3
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring4..ctor(local49) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring4 == 0)
                goto INSN_1826A35D2
            endif

		    if (sequenceAuthoring4 == 0)
                goto INSN_1826A52B1
            endif

		    INSN_1826A35D2:
		    local42[1] = sequenceAuthoring4
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring3 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring3..ctor(local42) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring3 == 0)
                goto INSN_1826A362F
            endif

		    if (selectorAuthoring3 == 0)
                goto INSN_1826A52D1
            endif

		    INSN_1826A362F:
		    local41[0] = selectorAuthoring3
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local60 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local61 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		    timePassedSinceInstantAuthoring..ctor(noAggroReturnDelay, "CombatPathfindingStartTime") //(Double timeInSeconds, String register)

		    if (timePassedSinceInstantAuthoring == 0)
                goto INSN_1826A36C2
            endif

		    if (timePassedSinceInstantAuthoring == 0)
                goto INSN_1826A52F1
            endif

		    INSN_1826A36C2:
		    local61[0] = timePassedSinceInstantAuthoring
		    ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		    pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		    if (pullPathAuthoring == 0)
                goto INSN_1826A3719
            endif

		    if (pullPathAuthoring == 0)
                goto INSN_1826A5311
            endif

		    INSN_1826A3719:
		    local61[1] = pullPathAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring4 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring4..ctor(local61) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring4 == 0)
                goto INSN_1826A3775
            endif

		    if (selectorAuthoring4 == 0)
                goto INSN_1826A5331
            endif

		    INSN_1826A3775:
		    local60[0] = selectorAuthoring4
		    ProjectM.Behaviours.SucceederAuthoring succeederAuthoring = new ProjectM.Behaviours.SucceederAuthoring()

		    succeederAuthoring..ctor(local60) //(BehaviourTreeNodeAuthoring[] children)

		    if (succeederAuthoring == 0)
                goto INSN_1826A37C9
            endif

		    if (succeederAuthoring == 0)
                goto INSN_1826A5351
            endif

		    INSN_1826A37C9:
		    local41[1] = succeederAuthoring
		    ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		    delayAuthoring2..ctor(1, 1) //(Single minTime, Single maxTime)

		    if (delayAuthoring2 == 0)
                goto INSN_1826A3824
            endif

		    if (delayAuthoring2 == 0)
                goto INSN_1826A5371
            endif

		    INSN_1826A3824:
		    local41[2] = delayAuthoring2
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring5 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring5..ctor(local41) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring5 == 0)
                goto INSN_1826A3881
            endif

		    if (sequenceAuthoring5 == 0)
                goto INSN_1826A5391
            endif

		    INSN_1826A3881:
		    local40[0] = sequenceAuthoring5
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 2 = 2

		    repeaterAuthoring..ctor(2, local40) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring == 0)
                goto INSN_1826A38DA
            endif

		    if (repeaterAuthoring == 0)
                goto INSN_1826A53B1
            endif

		    INSN_1826A38DA:
		    local37[1] = repeaterAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring6 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring6..ctor(local37) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring6 == 0)
                goto INSN_1826A3930
            endif

		    if (sequenceAuthoring6 == 0)
                goto INSN_1826A53D1
            endif

		    INSN_1826A3930:
		    local32[2] = sequenceAuthoring6
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local78 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		    ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring elapsedTimeToBlackboardAuthoring2 = new ProjectM.Behaviours.ElapsedTimeToBlackboardAuthoring()

		    elapsedTimeToBlackboardAuthoring2..ctor("CombatPathfindingStartTime") //(String register)

		    if (elapsedTimeToBlackboardAuthoring2 == 0)
                goto INSN_1826A39A5
            endif

		    if (elapsedTimeToBlackboardAuthoring2 == 0)
                goto INSN_1826A53F1
            endif

		    INSN_1826A39A5:
		    local78[0] = elapsedTimeToBlackboardAuthoring2
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local81 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local82 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local83 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.TimePassedSinceInstantAuthoring timePassedSinceInstantAuthoring2 = new ProjectM.Behaviours.TimePassedSinceInstantAuthoring()

		    timePassedSinceInstantAuthoring2..ctor(noAggroReturnDelay, "CombatPathfindingStartTime") //(Double timeInSeconds, String register)

		    if (timePassedSinceInstantAuthoring2 == 0)
                goto INSN_1826A3A44
            endif

		    if (timePassedSinceInstantAuthoring2 == 0)
                goto INSN_1826A5411
            endif

		    INSN_1826A3A44:
		    local83[0] = timePassedSinceInstantAuthoring2
		    ProjectM.Behaviours.TransitionAuthoring transitionAuthoring4 = new ProjectM.Behaviours.TransitionAuthoring()
		    System.Int32 64 = 64

		    transitionAuthoring4..ctor()

		    if (transitionAuthoring4 == 0)
                goto INSN_1826A3AAB
            endif

		    if (transitionAuthoring4 == 0)
                goto INSN_1826A5431
            endif

		    INSN_1826A3AAB:
		    local83[1] = transitionAuthoring4
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring7 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring7..ctor(local83) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring7 == 0)
                goto INSN_1826A3B08
            endif

		    if (sequenceAuthoring7 == 0)
                goto INSN_1826A5451
            endif

		    INSN_1826A3B08:
		    local82[0] = sequenceAuthoring7
		    ProjectM.Behaviours.HasPathInstantAuthoring hasPathInstantAuthoring = new ProjectM.Behaviours.HasPathInstantAuthoring()

		    hasPathInstantAuthoring..ctor()

		    if (hasPathInstantAuthoring == 0)
                goto INSN_1826A3B57
            endif

		    if (hasPathInstantAuthoring == 0)
                goto INSN_1826A5471
            endif

		    INSN_1826A3B57:
		    local82[1] = hasPathInstantAuthoring
		    ProjectM.Behaviours.SelectorAuthoring selectorAuthoring5 = new ProjectM.Behaviours.SelectorAuthoring()

		    selectorAuthoring5..ctor(local82) //(BehaviourTreeNodeAuthoring[] children)

		    if (selectorAuthoring5 == 0)
                goto INSN_1826A3BB4
            endif

		    if (selectorAuthoring5 == 0)
                goto INSN_1826A5491
            endif

		    INSN_1826A3BB4:
		    local81[0] = selectorAuthoring5
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		    ulong local96 = 0

		    repeaterAuthoring2..ctor(local96, local81) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring2 == 0)
                goto INSN_1826A3C0C
            endif

		    if (repeaterAuthoring2 == 0)
                goto INSN_1826A54B1
            endif

		    INSN_1826A3C0C:
		    local78[1] = repeaterAuthoring2
		    ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		    ulong local99 = 0

		    followPathAuthoring..ctor(local99) //(String pathRequestEntityRegister)

		    if (followPathAuthoring == 0)
                goto INSN_1826A3C5E
            endif

		    if (followPathAuthoring == 0)
                goto INSN_1826A54D1
            endif

		    INSN_1826A3C5E:
		    local78[2] = followPathAuthoring
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local100 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local101 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local102 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local103 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		    ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local104 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		    ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring isBlackboardEntityNullInstantAuthoring2 = new ProjectM.Behaviours.IsBlackboardEntityNullInstantAuthoring()

		    isBlackboardEntityNullInstantAuthoring2..ctor("TargetEntity") //(String inRegister)

		    if (isBlackboardEntityNullInstantAuthoring2 == 0)
                goto INSN_1826A3D23
            endif

		    if (isBlackboardEntityNullInstantAuthoring2 == 0)
                goto INSN_1826A54F1
            endif

		    INSN_1826A3D23:
		    local104[0] = isBlackboardEntityNullInstantAuthoring2
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring..ctor(local104) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring == 0)
                goto INSN_1826A3D82
            endif

		    if (inverterAuthoring == 0)
                goto INSN_1826A5511
            endif

		    INSN_1826A3D82:
		    local103[0] = inverterAuthoring
		    ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring entityInLineOfSightInstantAuthoring = new ProjectM.Behaviours.EntityInLineOfSightInstantAuthoring()

		    entityInLineOfSightInstantAuthoring..ctor("TargetEntity") //(String entityRegister)

		    if (entityInLineOfSightInstantAuthoring == 0)
                goto INSN_1826A3DD9
            endif

		    if (entityInLineOfSightInstantAuthoring == 0)
                goto INSN_1826A5531
            endif

		    INSN_1826A3DD9:
		    local103[1] = entityInLineOfSightInstantAuthoring
		    ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring8 = new ProjectM.Behaviours.SequenceAuthoring()

		    sequenceAuthoring8..ctor(local103) //(BehaviourTreeNodeAuthoring[] children)

		    if (sequenceAuthoring8 == 0)
                goto INSN_1826A3E35
            endif

		    if (sequenceAuthoring8 == 0)
                goto INSN_1826A5551
            endif

		    INSN_1826A3E35:
		    local102[0] = sequenceAuthoring8
		    ProjectM.Behaviours.InverterAuthoring inverterAuthoring2 = new ProjectM.Behaviours.InverterAuthoring()

		    inverterAuthoring2..ctor(local102) //(BehaviourTreeNodeAuthoring[] children)

		    if (inverterAuthoring2 == 0)
                goto INSN_1826A3E93
            endif

		    if (inverterAuthoring2 == 0)
                goto INSN_1826A5571
            endif

		    INSN_1826A3E93:
		    local101[0] = inverterAuthoring2
		    ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring3 = new ProjectM.Behaviours.RepeaterAuthoring()
		    System.Int32 1 = 1

		    repeaterAuthoring3..ctor(1, local101) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		    if (repeaterAuthoring3 == 0)
                goto INSN_1826A3EF4
            endif

		    if (repeaterAuthoring3 == 0)
                goto INSN_1826A5591
            endif

		    INSN_1826A3EF4:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition(System.Int32 maxExpansionsOverride)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_1826A5F02
            endif
		endif
        
		local1[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_1826A5EB7
        endif

		if (followPathAuthoring == 0)
            goto INSN_1826A5F22
        endif

		INSN_1826A5EB7:
		local1[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1826A5F02:

		INSN_1826A5F22:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathToTargetPosition(System.Single recalculationFrequency, System.Int32 maxExpansionsOverride)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring != 0)

		    if (findPathToPositionAuthoring == 0)
                goto INSN_1826A659F
            endif
		endif
        
		local2[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_1826A627D
        endif

		if (pullPathAuthoring == 0)
            goto INSN_1826A65BF
        endif

		INSN_1826A627D:
		local2[1] = pullPathAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local7 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor(recalculationFrequency, recalculationFrequency) //(Single minTime, Single maxTime)

		if (delayAuthoring == 0)
            goto INSN_1826A6318
        endif

		if (delayAuthoring == 0)
            goto INSN_1826A65DF
        endif

		INSN_1826A6318:
		local9[0] = delayAuthoring
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring2 = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring2..ctor("TargetPos", "PathRequestId", maxExpansionsOverride) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_1826A637F
        endif

		if (findPathToPositionAuthoring2 == 0)
            goto INSN_1826A65FF
        endif

		INSN_1826A637F:
		local9[1] = findPathToPositionAuthoring2
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_1826A63D6
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_1826A661F
        endif

		INSN_1826A63D6:
		local9[2] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1826A6432
        endif

		if (sequenceAuthoring == 0)
            goto INSN_1826A663F
        endif

		INSN_1826A6432:
		local8[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 1 = 1

		repeaterAuthoring..ctor(1, local8) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_1826A6493
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1826A665F
        endif

		INSN_1826A6493:
		local7[0] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()
		ulong local22 = 0

		followPathAuthoring..ctor(local22) //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_1826A64E5
        endif

		if (followPathAuthoring == 0)
            goto INSN_1826A667F
        endif

		INSN_1826A64E5:
		local7[1] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local25 = 0
		ulong local26 = 0

		parallelAuthoring..ctor(local26, local25, local7) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_1826A6543
        endif

		if (parallelAuthoring == 0)
            goto INSN_1826A669F
        endif

		INSN_1826A6543:
		local2[2] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_1826A659F:

		INSN_1826A65BF:

		INSN_1826A65DF:

		INSN_1826A65FF:

		INSN_1826A661F:

		INSN_1826A663F:

		INSN_1826A665F:

		INSN_1826A667F:

		INSN_1826A669F:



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
                goto INSN_1826A60B9
            endif
		endif
        
		local0[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_1826A6073
        endif

		if (followPathAuthoring == 0)
            goto INSN_1826A60D9
        endif

		INSN_1826A6073:
		local0[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local0) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1826A60B9:

		INSN_1826A60D9:



	Generated Pseudocode:

	Declaring Type: ProjectM.BehaviourTreeShared
	static ProjectM.Behaviours.BehaviourTreeNodeAuthoring PathAwayFromTargetPosition(System.Single minFleeDistanceFromTarget, System.Single maxFleeDistanceFromTarget)
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.RandomFloatToBlackboardAuthoring randomFloatToBlackboardAuthoring = new ProjectM.Behaviours.RandomFloatToBlackboardAuthoring()
		maxFleeDistanceFromTarget = minFleeDistanceFromTarget

		randomFloatToBlackboardAuthoring..ctor(maxFleeDistanceFromTarget, maxFleeDistanceFromTarget, "FleeDistance") //(Single minInclusive, Single maxExclusive, String register)

		if (randomFloatToBlackboardAuthoring != 0)

		    if (randomFloatToBlackboardAuthoring == 0)
                goto INSN_1826A5D27
            endif
		endif
        
		local2[0] = randomFloatToBlackboardAuthoring
		ProjectM.Behaviours.FindPathAwayFromPositionAuthoring findPathAwayFromPositionAuthoring = new ProjectM.Behaviours.FindPathAwayFromPositionAuthoring()

		findPathAwayFromPositionAuthoring..ctor("FleeDistance", "TargetPos", "PathRequestId") //(String targetDistanceRegister, String positionRegister, String pathRequestEntityRegister)

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_1826A5C7C
        endif

		if (findPathAwayFromPositionAuthoring == 0)
            goto INSN_1826A5D47
        endif

		INSN_1826A5C7C:
		local2[1] = findPathAwayFromPositionAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		followPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (followPathAuthoring == 0)
            goto INSN_1826A5CD3
        endif

		if (followPathAuthoring == 0)
            goto INSN_1826A5D67
        endif

		INSN_1826A5CD3:
		local2[2] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1826A5D27:

		INSN_1826A5D47:

		INSN_1826A5D67:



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
            goto INSN_182698F9C
        endif

		if (trySetEntityToPrimaryAggroTargetAuthoring == 0)
            goto INSN_18269904A
        endif

		INSN_182698F9C:
		local5[0] = trySetEntityToPrimaryAggroTargetAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_182698FFF
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18269906A
        endif

		INSN_182698FFF:
		local5[1] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local5) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_18269904A:

		INSN_18269906A:


