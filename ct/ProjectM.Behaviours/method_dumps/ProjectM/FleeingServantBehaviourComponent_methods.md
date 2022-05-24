Type: FleeingServantBehaviourComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring BuildTree(GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent castOptionsOverride = this.CastOptionsOverride
		ulong local4 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(castOptionsOverride, local4) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour = this.GenericFleeingBehaviour
		endif
        
		ulong local9 = 0

		System.Boolean boolean2 = UnityEngine.Object.op_Equality(castOptionsOverride, local9) //(Object x, Object y)

		if (boolean2 == False)
            goto INSN_18283FD37
        endif
		ulong local11 = 0

		System.Int64 workingSet = System.Environment.WorkingSet

		INSN_18283FD37:

		System.Int32 guidHash = castOptionsOverride.GuidHash
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local15 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[7]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.Initialize()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18283FD93
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18283FFA7
        endif

		INSN_18283FD93:
		local15[0] = behaviourTreeNodeAuthoring

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = this.Idle()

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18283FDD6
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_18283FFC7
        endif

		INSN_18283FDD6:
		local15[1] = behaviourTreeNodeAuthoring2

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = this.WalkToDestination()

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18283FE19
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_18283FFE7
        endif

		INSN_18283FE19:
		local15[2] = behaviourTreeNodeAuthoring3

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = this.TeleportToDestination()

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_18283FE5C
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182840007
        endif

		INSN_18283FE5C:
		local15[3] = behaviourTreeNodeAuthoring4
		ulong local24 = 0

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring5 = ProjectM.BehaviourTreeShared.GenericReturnBehaviour()

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_18283FE9C
        endif

		if (behaviourTreeNodeAuthoring5 == 0)
            goto INSN_182840027
        endif

		INSN_18283FE9C:
		local15[4] = behaviourTreeNodeAuthoring5
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour2 = this.GenericFleeingBehaviour

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring6 = genericFleeingBehaviour2.Combat()

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_18283FEE9
        endif

		if (behaviourTreeNodeAuthoring6 == 0)
            goto INSN_182840047
        endif

		INSN_18283FEE9:
		local15[5] = behaviourTreeNodeAuthoring6

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring7 = this.Flee()

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_18283FF2C
        endif

		if (behaviourTreeNodeAuthoring7 == 0)
            goto INSN_182840067
        endif

		INSN_18283FF2C:
		local15[6] = behaviourTreeNodeAuthoring7
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local15) //(BehaviourTreeNodeAuthoring[] children)
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour3 = this.GenericFleeingBehaviour
		System.Boolean forceAimInMoveDirection = genericFleeingBehaviour3.ForceAimInMoveDirection

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring8 = ProjectM.BehaviourTreeShared.WithGlobalLogic()
		return behaviourTreeNodeAuthoring8
		throw new System.NullReferenceException()

		INSN_18283FFA7:

		INSN_18283FFC7:

		INSN_18283FFE7:

		INSN_182840007:

		INSN_182840027:

		INSN_182840047:

		INSN_182840067:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Initialize()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		ulong local4 = 0

		isInStateInstantAuthoring..ctor(local4, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_1828418FA
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring..ctor("HomePos") //(String register)

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_1828417EE
        endif

		if (spawnPositionToBlackboardAuthoring == 0)
            goto INSN_18284191A
        endif

		INSN_1828417EE:
		local1[1] = spawnPositionToBlackboardAuthoring
		ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring spawnPositionToBlackboardAuthoring2 = new ProjectM.Behaviours.SpawnPositionToBlackboardAuthoring()

		spawnPositionToBlackboardAuthoring2..ctor("IdleDisruptedPos") //(String register)

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_182841845
        endif

		if (spawnPositionToBlackboardAuthoring2 == 0)
            goto INSN_18284193A
        endif

		INSN_182841845:
		local1[2] = spawnPositionToBlackboardAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1828418AB
        endif

		if (transitionAuthoring == 0)
            goto INSN_18284195A
        endif

		INSN_1828418AB:
		local1[3] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1828418FA:

		INSN_18284191A:

		INSN_18284193A:

		INSN_18284195A:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Idle()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()
		System.Int32 2 = 2

		isInStateInstantAuthoring..ctor(2, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182841530
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.KillAllMinionsAuthoring killAllMinionsAuthoring = new ProjectM.Behaviours.KillAllMinionsAuthoring()

		killAllMinionsAuthoring..ctor()

		if (killAllMinionsAuthoring == 0)
            goto INSN_1828410D3
        endif

		if (killAllMinionsAuthoring == 0)
            goto INSN_182841550
        endif

		INSN_1828410D3:
		local1[1] = killAllMinionsAuthoring
		ProjectM.Behaviours.ResetAllCooldownsAuthoring resetAllCooldownsAuthoring = new ProjectM.Behaviours.ResetAllCooldownsAuthoring()

		resetAllCooldownsAuthoring..ctor()

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_182841122
        endif

		if (resetAllCooldownsAuthoring == 0)
            goto INSN_182841570
        endif

		INSN_182841122:
		local1[2] = resetAllCooldownsAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182841182
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182841590
        endif

		INSN_182841182:
		local8[0] = behaviourTreeNodeAuthoring
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828411D2
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828415B0
        endif

		INSN_1828411D2:
		local8[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local16 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.TryFindServantRoamPathAuthoring tryFindServantRoamPathAuthoring = new ProjectM.Behaviours.TryFindServantRoamPathAuthoring()

		tryFindServantRoamPathAuthoring..ctor("TargetPosition", "PathRequestId") //(String outPosition, String outPathRequestEntityRegister)

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_182841275
        endif

		if (tryFindServantRoamPathAuthoring == 0)
            goto INSN_1828415D0
        endif

		INSN_182841275:
		local18[0] = tryFindServantRoamPathAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1828412DD
        endif

		if (transitionAuthoring == 0)
            goto INSN_1828415F0
        endif

		INSN_1828412DD:
		local18[1] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_18284133A
        endif

		if (sequenceAuthoring == 0)
            goto INSN_182841610
        endif

		INSN_18284133A:
		local17[0] = sequenceAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 0.5
		delayAuthoring.MaxTime = 0.5

		if (delayAuthoring == 0)
            goto INSN_182841630
        endif
		local17[1] = delayAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local17) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_18284141D
        endif

		if (selectorAuthoring == 0)
            goto INSN_182841650
        endif

		INSN_18284141D:
		local16[0] = selectorAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local16) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182841474
        endif

		if (repeaterAuthoring == 0)
            goto INSN_182841670
        endif

		INSN_182841474:
		local8[2] = repeaterAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_1828414D5
        endif

		if (parallelAuthoring == 0)
            goto INSN_182841690
        endif

		INSN_1828414D5:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring2
		throw new System.NullReferenceException()

		INSN_182841530:

		INSN_182841550:

		INSN_182841570:

		INSN_182841590:

		INSN_1828415B0:

		INSN_1828415D0:

		INSN_1828415F0:

		INSN_182841610:

		INSN_182841630:

		INSN_182841650:

		INSN_182841670:

		INSN_182841690:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring WalkToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[6]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x2000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_18284255D
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring == 0)
            goto INSN_182841EB8
        endif

		if (pullPathAuthoring == 0)
            goto INSN_18284257D
        endif

		INSN_182841EB8:
		local1[1] = pullPathAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		ulong local8 = 0

		setMoveSpeedAuthoring..ctor(local8) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_182841F0A
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_18284259D
        endif

		INSN_182841F0A:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = this.CombatTransition()

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182841F6A
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_1828425BD
        endif

		INSN_182841F6A:
		local9[0] = behaviourTreeNodeAuthoring
		System.Single decayDamagePercentage = this.DecayDamagePercentage
		System.Single decayDamageFrequency = this.DecayDamageFrequency
		System.Single regenerateHealthFrequency = this.RegenerateHealthFrequency

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.CombatServantBehaviourComponent.HealthRegAndDecay(regenerateHealthFrequency, decayDamageFrequency, decayDamagePercentage) //(Single healthFrequency, Single decayFrequency, Single decayDamagePercentage)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182841FBA
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828425DD
        endif

		INSN_182841FBA:
		local9[1] = behaviourTreeNodeAuthoring2
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local17 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local18 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 0.5
		delayAuthoring.MaxTime = 0.5

		if (delayAuthoring == 0)
            goto INSN_1828425FD
        endif
		local18[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local21 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local22 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.FindPathToPositionAuthoring findPathToPositionAuthoring = new ProjectM.Behaviours.FindPathToPositionAuthoring()

		findPathToPositionAuthoring..ctor("TargetPosition", "PathRequestId", 500) //(String targetPosRegister, String pathRequestEntityRegister, Int32 maxExpansionsOverride)

		if (findPathToPositionAuthoring == 0)
            goto INSN_18284210B
        endif

		if (findPathToPositionAuthoring == 0)
            goto INSN_18284261D
        endif

		INSN_18284210B:
		local22[0] = findPathToPositionAuthoring
		ProjectM.Behaviours.PullPathAuthoring pullPathAuthoring2 = new ProjectM.Behaviours.PullPathAuthoring()

		pullPathAuthoring2..ctor("PathRequestId") //(String pathRequestEntityRegister)

		if (pullPathAuthoring2 == 0)
            goto INSN_182842162
        endif

		if (pullPathAuthoring2 == 0)
            goto INSN_18284263D
        endif

		INSN_182842162:
		local22[1] = pullPathAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local22) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_1828421BE
        endif

		if (sequenceAuthoring == 0)
            goto INSN_18284265D
        endif

		INSN_1828421BE:
		local21[0] = sequenceAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182842225
        endif

		if (transitionAuthoring == 0)
            goto INSN_18284267D
        endif

		INSN_182842225:
		local21[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local21) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182842279
        endif

		if (selectorAuthoring == 0)
            goto INSN_18284269D
        endif

		INSN_182842279:
		local18[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local18) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_1828422D7
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_1828426BD
        endif

		INSN_1828422D7:
		local17[0] = sequenceAuthoring2
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local17) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182842331
        endif

		if (repeaterAuthoring == 0)
            goto INSN_1828426DD
        endif

		INSN_182842331:
		local9[2] = repeaterAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		if (constant126 != 0)
            goto INSN_182842375
        endif

		INSN_182842375:

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_1828426FD
        endif
		local9[3] = followPathAuthoring
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()
		ulong local41 = 0
		System.Int32 2 = 2

		parallelAuthoring..ctor(local41, 2, local9) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182842418
        endif

		if (parallelAuthoring == 0)
            goto INSN_18284271D
        endif

		INSN_182842418:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring2 = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring2..ctor()
		delayAuthoring2.MinTime = 2
		delayAuthoring2.MaxTime = 6

		if (delayAuthoring2 == 0)
            goto INSN_18284273D
        endif
		local1[4] = delayAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_182842502
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_18284275D
        endif

		INSN_182842502:
		local1[5] = transitionAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring3
		throw new System.NullReferenceException()

		INSN_18284255D:

		INSN_18284257D:

		INSN_18284259D:

		INSN_1828425BD:

		INSN_1828425DD:

		INSN_1828425FD:

		INSN_18284261D:

		INSN_18284263D:

		INSN_18284265D:

		INSN_18284267D:

		INSN_18284269D:

		INSN_1828426BD:

		INSN_1828426DD:

		INSN_1828426FD:

		INSN_18284271D:

		INSN_18284273D:

		INSN_18284275D:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring TeleportToDestination()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[5]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(0x4000, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182841C6B
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.TeleportAuthoring teleportAuthoring = new ProjectM.Behaviours.TeleportAuthoring()

		teleportAuthoring..ctor("InteractPointPosition") //(String positionRegister)

		if (teleportAuthoring == 0)
            goto INSN_182841AD9
        endif

		if (teleportAuthoring == 0)
            goto INSN_182841C8B
        endif

		INSN_182841AD9:
		local1[1] = teleportAuthoring
		ProjectM.Behaviours.LookAlongRotationAuthoring lookAlongRotationAuthoring = new ProjectM.Behaviours.LookAlongRotationAuthoring()

		lookAlongRotationAuthoring..ctor(True, "InteractPointRotation") //(Boolean succeedOnCompletion, String register)

		if (lookAlongRotationAuthoring == 0)
            goto INSN_182841B32
        endif

		if (lookAlongRotationAuthoring == 0)
            goto INSN_182841CAB
        endif

		INSN_182841B32:
		local1[2] = lookAlongRotationAuthoring
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = 6
		delayAuthoring.MaxTime = 6

		if (delayAuthoring == 0)
            goto INSN_182841CCB
        endif
		local1[3] = delayAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 2 = 2

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182841C1C
        endif

		if (transitionAuthoring == 0)
            goto INSN_182841CEB
        endif

		INSN_182841C1C:
		local1[4] = transitionAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_182841C6B:

		INSN_182841C8B:

		INSN_182841CAB:

		INSN_182841CCB:

		INSN_182841CEB:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring Flee()
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[4]
		ProjectM.Behaviours.IsInStateInstantAuthoring isInStateInstantAuthoring = new ProjectM.Behaviours.IsInStateInstantAuthoring()

		isInStateInstantAuthoring..ctor(128, local1) //(GenericEnemyState state, BehaviourTreeNodeAuthoring[] children)

		if (isInStateInstantAuthoring != 0)

		    if (isInStateInstantAuthoring == 0)
                goto INSN_182840D17
            endif
		endif
        
		local1[0] = isInStateInstantAuthoring
		ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring currentPositionToBlackboardAuthoring = new ProjectM.Behaviours.CurrentPositionToBlackboardAuthoring()

		currentPositionToBlackboardAuthoring..ctor()
		currentPositionToBlackboardAuthoring.Register = "IdleDisruptedPos"

		if (currentPositionToBlackboardAuthoring == 0)
            goto INSN_182840D37
        endif
		local1[1] = currentPositionToBlackboardAuthoring
		ProjectM.Behaviours.SetMoveSpeedAuthoring setMoveSpeedAuthoring = new ProjectM.Behaviours.SetMoveSpeedAuthoring()
		System.Int32 1 = 1

		setMoveSpeedAuthoring..ctor(1) //(AiMoveSpeed speed)

		if (setMoveSpeedAuthoring == 0)
            goto INSN_1828406A1
        endif

		if (setMoveSpeedAuthoring == 0)
            goto INSN_182840D57
        endif

		INSN_1828406A1:
		local1[2] = setMoveSpeedAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local8 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[3]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local10 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour = this.GenericFleeingBehaviour
		System.Single targetDistanceMax = genericFleeingBehaviour.TargetDistanceMax
		System.Single targetDistanceMin = genericFleeingBehaviour.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin, targetDistanceMax) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_18284073E
        endif

		if (behaviourTreeNodeAuthoring == 0)
            goto INSN_182840D77
        endif

		INSN_18284073E:
		local10[0] = behaviourTreeNodeAuthoring
		ProjectM.Behaviours.FollowPathAuthoring followPathAuthoring = new ProjectM.Behaviours.FollowPathAuthoring()

		if (constant60 != 0)
            goto INSN_182840782
        endif

		INSN_182840782:

		followPathAuthoring..ctor()

		if (followPathAuthoring == 0)
            goto INSN_182840D97
        endif
		local10[1] = followPathAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local10) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring == 0)
            goto INSN_182840822
        endif

		if (sequenceAuthoring == 0)
            goto INSN_182840DB7
        endif

		INSN_182840822:
		local9[0] = sequenceAuthoring
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring..ctor(2, local9) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring == 0)
            goto INSN_182840883
        endif

		if (repeaterAuthoring == 0)
            goto INSN_182840DD7
        endif

		INSN_182840883:
		local8[0] = repeaterAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local23 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[1]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local24 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour2 = this.GenericFleeingBehaviour
		System.Single updateFrequencyMin = genericFleeingBehaviour2.UpdateFrequencyMin
		System.Single updateFrequencyMax = genericFleeingBehaviour2.UpdateFrequencyMax
		ProjectM.Behaviours.DelayAuthoring delayAuthoring = new ProjectM.Behaviours.DelayAuthoring()

		delayAuthoring..ctor()
		delayAuthoring.MinTime = updateFrequencyMin
		delayAuthoring.MaxTime = updateFrequencyMax

		if (delayAuthoring == 0)
            goto INSN_182840DF7
        endif
		local24[0] = delayAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local30 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local31 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring2 = ProjectM.GenericFleeingBehaviourComponent.TryGetAggroOrAlertTarget("TargetEntity") //(String sourceEntity)

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_1828409D8
        endif

		if (behaviourTreeNodeAuthoring2 == 0)
            goto INSN_182840E17
        endif

		INSN_1828409D8:
		local31[0] = behaviourTreeNodeAuthoring2
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour3 = this.GenericFleeingBehaviour
		System.Single targetDistanceMax2 = genericFleeingBehaviour3.TargetDistanceMax
		System.Single targetDistanceMin2 = genericFleeingBehaviour3.TargetDistanceMin

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring3 = ProjectM.GenericFleeingBehaviourComponent.RenewPath(targetDistanceMin2, targetDistanceMax2) //(Single minDistance, Single maxDistance)

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182840A30
        endif

		if (behaviourTreeNodeAuthoring3 == 0)
            goto INSN_182840E37
        endif

		INSN_182840A30:
		local31[1] = behaviourTreeNodeAuthoring3
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring2 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring2..ctor(local31) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring2 == 0)
            goto INSN_182840A8C
        endif

		if (sequenceAuthoring2 == 0)
            goto INSN_182840E57
        endif

		INSN_182840A8C:
		local30[0] = sequenceAuthoring2
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 64 = 64

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_182840AF3
        endif

		if (transitionAuthoring == 0)
            goto INSN_182840E77
        endif

		INSN_182840AF3:
		local30[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local30) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182840B47
        endif

		if (selectorAuthoring == 0)
            goto INSN_182840E97
        endif

		INSN_182840B47:
		local24[1] = selectorAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring3 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring3..ctor(local24) //(BehaviourTreeNodeAuthoring[] children)

		if (sequenceAuthoring3 == 0)
            goto INSN_182840BA5
        endif

		if (sequenceAuthoring3 == 0)
            goto INSN_182840EB7
        endif

		INSN_182840BA5:
		local23[0] = sequenceAuthoring3
		ProjectM.Behaviours.RepeaterAuthoring repeaterAuthoring2 = new ProjectM.Behaviours.RepeaterAuthoring()
		System.Int32 2 = 2

		repeaterAuthoring2..ctor(2, local23) //(RepeaterPolicy policy, BehaviourTreeNodeAuthoring[] children)

		if (repeaterAuthoring2 == 0)
            goto INSN_182840BFF
        endif

		if (repeaterAuthoring2 == 0)
            goto INSN_182840ED7
        endif

		INSN_182840BFF:
		local8[1] = repeaterAuthoring2
		ProjectM.GenericFleeingBehaviourComponent genericFleeingBehaviour4 = this.GenericFleeingBehaviour
		System.Boolean alertAllies = genericFleeingBehaviour4.AlertAllies

		ProjectM.Behaviours.BehaviourTreeNodeAuthoring behaviourTreeNodeAuthoring4 = ProjectM.BehaviourTreeShared.CreateAlertAlliesNode(alertAllies) //(Boolean alertAllies)

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182840C50
        endif

		if (behaviourTreeNodeAuthoring4 == 0)
            goto INSN_182840EF7
        endif

		INSN_182840C50:
		local8[2] = behaviourTreeNodeAuthoring4
		ProjectM.Behaviours.ParallelAuthoring parallelAuthoring = new ProjectM.Behaviours.ParallelAuthoring()

		parallelAuthoring..ctor(2, 2, local8) //(ParallelPolicy successPolicy, ParallelPolicy failPolicy, BehaviourTreeNodeAuthoring[] children)

		if (parallelAuthoring == 0)
            goto INSN_182840CB1
        endif

		if (parallelAuthoring == 0)
            goto INSN_182840F17
        endif

		INSN_182840CB1:
		local1[3] = parallelAuthoring
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring4 = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring4..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring4
		throw new System.NullReferenceException()

		INSN_182840D17:

		INSN_182840D37:

		INSN_182840D57:

		INSN_182840D77:

		INSN_182840D97:

		INSN_182840DB7:

		INSN_182840DD7:

		INSN_182840DF7:

		INSN_182840E17:

		INSN_182840E37:

		INSN_182840E57:

		INSN_182840E77:

		INSN_182840E97:

		INSN_182840EB7:

		INSN_182840ED7:

		INSN_182840EF7:

		INSN_182840F17:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	ProjectM.Behaviours.BehaviourTreeNodeAuthoring CombatTransition()

		if (constant1 == 0)
		endif
        
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local1 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local2 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAggroTargetMonitorAuthoring hasAggroTargetMonitorAuthoring = new ProjectM.Behaviours.HasAggroTargetMonitorAuthoring()

		hasAggroTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_182840172
        endif

		if (hasAggroTargetMonitorAuthoring == 0)
            goto INSN_1828403B0
        endif

		INSN_182840172:
		local2[0] = hasAggroTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring..ctor()

		if (transitionAuthoring == 0)
            goto INSN_1828401D8
        endif

		if (transitionAuthoring == 0)
            goto INSN_1828403D0
        endif

		INSN_1828401D8:
		local2[1] = transitionAuthoring
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring..ctor(local2) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring == 0)
            goto INSN_182840234
        endif

		if (selectorAuthoring == 0)
            goto INSN_1828403F0
        endif

		INSN_182840234:
		local1[0] = selectorAuthoring
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring[] local9 = new ProjectM.Behaviours.BehaviourTreeNodeAuthoring[2]
		ProjectM.Behaviours.HasAlertTargetMonitorAuthoring hasAlertTargetMonitorAuthoring = new ProjectM.Behaviours.HasAlertTargetMonitorAuthoring()

		hasAlertTargetMonitorAuthoring..ctor(True) //(Boolean invert)

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_1828402A3
        endif

		if (hasAlertTargetMonitorAuthoring == 0)
            goto INSN_182840410
        endif

		INSN_1828402A3:
		local9[0] = hasAlertTargetMonitorAuthoring
		ProjectM.Behaviours.TransitionAuthoring transitionAuthoring2 = new ProjectM.Behaviours.TransitionAuthoring()
		System.Int32 8 = 8

		transitionAuthoring2..ctor()

		if (transitionAuthoring2 == 0)
            goto INSN_182840309
        endif

		if (transitionAuthoring2 == 0)
            goto INSN_182840430
        endif

		INSN_182840309:
		local9[1] = transitionAuthoring2
		ProjectM.Behaviours.SelectorAuthoring selectorAuthoring2 = new ProjectM.Behaviours.SelectorAuthoring()

		selectorAuthoring2..ctor(local9) //(BehaviourTreeNodeAuthoring[] children)

		if (selectorAuthoring2 == 0)
            goto INSN_18284035C
        endif

		if (selectorAuthoring2 == 0)
            goto INSN_182840450
        endif

		INSN_18284035C:
		local1[1] = selectorAuthoring2
		ProjectM.Behaviours.SequenceAuthoring sequenceAuthoring = new ProjectM.Behaviours.SequenceAuthoring()

		sequenceAuthoring..ctor(local1) //(BehaviourTreeNodeAuthoring[] children)
		return sequenceAuthoring
		throw new System.NullReferenceException()

		INSN_1828403B0:

		INSN_1828403D0:

		INSN_1828403F0:

		INSN_182840410:

		INSN_182840430:

		INSN_182840450:



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	System.Void Start()



	Generated Pseudocode:

	Declaring Type: ProjectM.FleeingServantBehaviourComponent
	System.Void .ctor()
		this.DecayDamagePercentage = 0.00083333335
		this.DecayDamageFrequency = 1
		this.RegenerateHealthPercentage = 0.00083333335
		this.RegenerateHealthFrequency = 1

		base..ctor()
		return


