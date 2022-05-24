Type: BehaviourTreePartials


	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreePartials
	System.Void Expand(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, System.Boolean shouldTick, ProjectM.Behaviours.BehaviourTreeResult& result)
		. = 0

		this.GeneratedExpansion()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreePartials
	System.Void Abort(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)

		this.GeneratedAbortion()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreePartials
	System.Void GeneratedExpansion(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.NodeDataPtr nodeDataPtr, System.Boolean shouldTick, ProjectM.Behaviours.BehaviourTreeResult& result)
		ProjectM.Behaviours.BehaviourTreeNodeType type = node.Type

		if (type <= 152)
		     += constant157

		    ProjectM.Behaviours.Bool_IsTrueInstant bool_IsTrueInstant = .Read<ProjectM.Behaviours.Bool_IsTrueInstant>()
		    ulong local10 = 0

		    if ( != local10)
                goto INSN_180EADCD8
            endif

		    ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult = bool_IsTrueInstant.Initialize()
		    bool_IsTrueInstant.Condition = behaviourTreeResult
		endif
        
		return

		ProjectM.Behaviours.Bool_IsTrueMonitor bool_IsTrueMonitor = .Read<ProjectM.Behaviours.Bool_IsTrueMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult2 = bool_IsTrueMonitor.Tick()

		ProjectM.Behaviours.DamageTakenInstant damageTakenInstant = bool_IsTrueMonitor.Read<ProjectM.Behaviours.DamageTakenInstant>()
		ulong local16 = 0

		if ( != local16)
            goto INSN_180EADD01
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult3 = damageTakenInstant.Initialize()

		ProjectM.Behaviours.DamageTakenMonitor damageTakenMonitor = damageTakenInstant.Read<ProjectM.Behaviours.DamageTakenMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult4 = damageTakenMonitor.Tick()

		ProjectM.Behaviours.DeaggroReasonEqualsInstant deaggroReasonEqualsInstant = damageTakenMonitor.Read<ProjectM.Behaviours.DeaggroReasonEqualsInstant>()
		ulong local22 = 0

		if ( != local22)
            goto INSN_180EADD2A
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult5 = deaggroReasonEqualsInstant.Initialize()

		ProjectM.Behaviours.DeaggroReasonEqualsMonitor deaggroReasonEqualsMonitor = deaggroReasonEqualsInstant.Read<ProjectM.Behaviours.DeaggroReasonEqualsMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult6 = deaggroReasonEqualsMonitor.Tick()

		ProjectM.Behaviours.EntityInConeInstant entityInConeInstant = deaggroReasonEqualsMonitor.Read<ProjectM.Behaviours.EntityInConeInstant>()
		ulong local28 = 0

		if ( != local28)
            goto INSN_180EADD53
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult7 = entityInConeInstant.Initialize()

		ProjectM.Behaviours.EntityInConeMonitor entityInConeMonitor = entityInConeInstant.Read<ProjectM.Behaviours.EntityInConeMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult8 = entityInConeMonitor.Tick()

		ProjectM.Behaviours.Float_GreaterThanInstant float_GreaterThanInstant = entityInConeMonitor.Read<ProjectM.Behaviours.Float_GreaterThanInstant>()
		ulong local34 = 0

		if ( != local34)
            goto INSN_180EADD7C
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult9 = float_GreaterThanInstant.Initialize()

		ProjectM.Behaviours.Float_GreaterThanMonitor float_GreaterThanMonitor = float_GreaterThanInstant.Read<ProjectM.Behaviours.Float_GreaterThanMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult10 = float_GreaterThanMonitor.Tick()

		ProjectM.Behaviours.Float_LessThanInstant float_LessThanInstant = float_GreaterThanMonitor.Read<ProjectM.Behaviours.Float_LessThanInstant>()
		ulong local40 = 0

		if ( != local40)
            goto INSN_180EADDA5
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult11 = float_LessThanInstant.Initialize()

		ProjectM.Behaviours.Float_LessThanMonitor float_LessThanMonitor = float_LessThanInstant.Read<ProjectM.Behaviours.Float_LessThanMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult12 = float_LessThanMonitor.Tick()

		ProjectM.Behaviours.HasAggroTargetInstant hasAggroTargetInstant = float_LessThanMonitor.Read<ProjectM.Behaviours.HasAggroTargetInstant>()
		ulong local46 = 0

		if ( != local46)
            goto INSN_180EADDCE
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult13 = hasAggroTargetInstant.Initialize()

		ProjectM.Behaviours.HasAggroTargetMonitor hasAggroTargetMonitor = hasAggroTargetInstant.Read<ProjectM.Behaviours.HasAggroTargetMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult14 = hasAggroTargetMonitor.Tick()

		ProjectM.Behaviours.HasAlertTargetInstant hasAlertTargetInstant = hasAggroTargetMonitor.Read<ProjectM.Behaviours.HasAlertTargetInstant>()
		ulong local52 = 0

		if ( != local52)
            goto INSN_180EADDF7
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult15 = hasAlertTargetInstant.Initialize()

		ProjectM.Behaviours.HasAlertTargetMonitor hasAlertTargetMonitor = hasAlertTargetInstant.Read<ProjectM.Behaviours.HasAlertTargetMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult16 = hasAlertTargetMonitor.Tick()

		ProjectM.Behaviours.HasFollowTargetInstant hasFollowTargetInstant = hasAlertTargetMonitor.Read<ProjectM.Behaviours.HasFollowTargetInstant>()
		ulong local58 = 0

		if ( != local58)
            goto INSN_180EADE20
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult17 = hasFollowTargetInstant.Initialize()

		ProjectM.Behaviours.HasFollowTargetMonitor hasFollowTargetMonitor = hasFollowTargetInstant.Read<ProjectM.Behaviours.HasFollowTargetMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult18 = hasFollowTargetMonitor.Tick()

		ProjectM.Behaviours.HasPathInstant hasPathInstant = hasFollowTargetMonitor.Read<ProjectM.Behaviours.HasPathInstant>()
		ulong local64 = 0

		if ( != local64)
            goto INSN_180EADE49
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult19 = hasPathInstant.Initialize()

		ProjectM.Behaviours.HasPathMonitor hasPathMonitor = hasPathInstant.Read<ProjectM.Behaviours.HasPathMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult20 = hasPathMonitor.Tick()

		ProjectM.Behaviours.HealthPercentageLessThanInstant healthPercentageLessThanInstant = hasPathMonitor.Read<ProjectM.Behaviours.HealthPercentageLessThanInstant>()
		ulong local70 = 0

		if ( != local70)
            goto INSN_180EADE72
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult21 = healthPercentageLessThanInstant.Initialize()

		ProjectM.Behaviours.HealthPercentageLessThanMonitor healthPercentageLessThanMonitor = healthPercentageLessThanInstant.Read<ProjectM.Behaviours.HealthPercentageLessThanMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult22 = healthPercentageLessThanMonitor.Tick()

		ProjectM.Behaviours.EntityInLineOfSightInstant entityInLineOfSightInstant = healthPercentageLessThanMonitor.Read<ProjectM.Behaviours.EntityInLineOfSightInstant>()
		ulong local76 = 0

		if ( != local76)
            goto INSN_180EADE9B
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult23 = entityInLineOfSightInstant.Initialize()

		ProjectM.Behaviours.EntityInLineOfSightMonitor entityInLineOfSightMonitor = entityInLineOfSightInstant.Read<ProjectM.Behaviours.EntityInLineOfSightMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult24 = entityInLineOfSightMonitor.Tick()

		ProjectM.Behaviours.PositionInLineOfSightInstant positionInLineOfSightInstant = entityInLineOfSightMonitor.Read<ProjectM.Behaviours.PositionInLineOfSightInstant>()
		ulong local82 = 0

		if ( != local82)
            goto INSN_180EADEC4
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult25 = positionInLineOfSightInstant.Initialize()

		ProjectM.Behaviours.PositionInLineOfSightMonitor positionInLineOfSightMonitor = positionInLineOfSightInstant.Read<ProjectM.Behaviours.PositionInLineOfSightMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult26 = positionInLineOfSightMonitor.Tick()

		ProjectM.Behaviours.EntityInPathfindingLineOfSightInstant entityInPathfindingLineOfSightInstant = positionInLineOfSightMonitor.Read<ProjectM.Behaviours.EntityInPathfindingLineOfSightInstant>()
		ulong local88 = 0

		if ( != local88)
            goto INSN_180EADEED
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult27 = entityInPathfindingLineOfSightInstant.Initialize()

		ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitor entityInPathfindingLineOfSightMonitor = entityInPathfindingLineOfSightInstant.Read<ProjectM.Behaviours.EntityInPathfindingLineOfSightMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult28 = entityInPathfindingLineOfSightMonitor.Tick()

		ProjectM.Behaviours.PositionInPathfindingLineOfSightInstant positionInPathfindingLineOfSightInstant = entityInPathfindingLineOfSightMonitor.Read<ProjectM.Behaviours.PositionInPathfindingLineOfSightInstant>()
		ulong local94 = 0

		if ( != local94)
            goto INSN_180EADF16
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult29 = positionInPathfindingLineOfSightInstant.Initialize()

		ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitor positionInPathfindingLineOfSightMonitor = positionInPathfindingLineOfSightInstant.Read<ProjectM.Behaviours.PositionInPathfindingLineOfSightMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult30 = positionInPathfindingLineOfSightMonitor.Tick()

		ProjectM.Behaviours.Int_EqualsInstant int_EqualsInstant = positionInPathfindingLineOfSightMonitor.Read<ProjectM.Behaviours.Int_EqualsInstant>()
		ulong local100 = 0

		if ( != local100)
            goto INSN_180EADF3F
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult31 = int_EqualsInstant.Initialize()

		ProjectM.Behaviours.Int_EqualsMonitor int_EqualsMonitor = int_EqualsInstant.Read<ProjectM.Behaviours.Int_EqualsMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult32 = int_EqualsMonitor.Tick()

		ProjectM.Behaviours.Int_GreaterThanInstant int_GreaterThanInstant = int_EqualsMonitor.Read<ProjectM.Behaviours.Int_GreaterThanInstant>()
		ulong local106 = 0

		if ( != local106)
            goto INSN_180EADF68
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult33 = int_GreaterThanInstant.Initialize()

		ProjectM.Behaviours.Int_GreaterThanMonitor int_GreaterThanMonitor = int_GreaterThanInstant.Read<ProjectM.Behaviours.Int_GreaterThanMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult34 = int_GreaterThanMonitor.Tick()

		ProjectM.Behaviours.Int_LessThanInstant int_LessThanInstant = int_GreaterThanMonitor.Read<ProjectM.Behaviours.Int_LessThanInstant>()
		ulong local112 = 0

		if ( != local112)
            goto INSN_180EADF91
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult35 = int_LessThanInstant.Initialize()

		ProjectM.Behaviours.Int_LessThanMonitor int_LessThanMonitor = int_LessThanInstant.Read<ProjectM.Behaviours.Int_LessThanMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult36 = int_LessThanMonitor.Tick()

		ProjectM.Behaviours.IsBehindInstant isBehindInstant = int_LessThanMonitor.Read<ProjectM.Behaviours.IsBehindInstant>()
		ulong local118 = 0

		if ( != local118)
            goto INSN_180EADFBA
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult37 = isBehindInstant.Initialize()

		ProjectM.Behaviours.IsBehindMonitor isBehindMonitor = isBehindInstant.Read<ProjectM.Behaviours.IsBehindMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult38 = isBehindMonitor.Tick()

		ProjectM.Behaviours.IsBlackboardEntityNullInstant isBlackboardEntityNullInstant = isBehindMonitor.Read<ProjectM.Behaviours.IsBlackboardEntityNullInstant>()
		ulong local124 = 0

		if ( != local124)
            goto INSN_180EADFE3
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult39 = isBlackboardEntityNullInstant.Initialize()

		ProjectM.Behaviours.IsBlackboardEntityNullMonitor isBlackboardEntityNullMonitor = isBlackboardEntityNullInstant.Read<ProjectM.Behaviours.IsBlackboardEntityNullMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult40 = isBlackboardEntityNullMonitor.Tick()

		ProjectM.Behaviours.IsBusyInstant isBusyInstant = isBlackboardEntityNullMonitor.Read<ProjectM.Behaviours.IsBusyInstant>()
		ulong local130 = 0

		if ( != local130)
            goto INSN_180EAE00C
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult41 = isBusyInstant.Initialize()

		ProjectM.Behaviours.IsBusyMonitor isBusyMonitor = isBusyInstant.Read<ProjectM.Behaviours.IsBusyMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult42 = isBusyMonitor.Tick()

		ProjectM.Behaviours.IsFollowerStationaryInstant isFollowerStationaryInstant = isBusyMonitor.Read<ProjectM.Behaviours.IsFollowerStationaryInstant>()
		ulong local136 = 0

		if ( != local136)
            goto INSN_180EAE035
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult43 = isFollowerStationaryInstant.Initialize()

		ProjectM.Behaviours.IsFollowerStationaryMonitor isFollowerStationaryMonitor = isFollowerStationaryInstant.Read<ProjectM.Behaviours.IsFollowerStationaryMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult44 = isFollowerStationaryMonitor.Tick()

		ProjectM.Behaviours.IsInFollowModeInstant isInFollowModeInstant = isFollowerStationaryMonitor.Read<ProjectM.Behaviours.IsInFollowModeInstant>()
		ulong local142 = 0

		if ( != local142)
            goto INSN_180EAE05E
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult45 = isInFollowModeInstant.Initialize()

		ProjectM.Behaviours.IsInFollowModeMonitor isInFollowModeMonitor = isInFollowModeInstant.Read<ProjectM.Behaviours.IsInFollowModeMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult46 = isInFollowModeMonitor.Tick()

		ProjectM.Behaviours.IsMovingInstant isMovingInstant = isInFollowModeMonitor.Read<ProjectM.Behaviours.IsMovingInstant>()
		ulong local148 = 0

		if ( != local148)
            goto INSN_180EAE087
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult47 = isMovingInstant.Initialize()

		ProjectM.Behaviours.IsMovingMonitor isMovingMonitor = isMovingInstant.Read<ProjectM.Behaviours.IsMovingMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult48 = isMovingMonitor.Tick()

		ProjectM.Behaviours.IsServantDecayingInstant isServantDecayingInstant = isMovingMonitor.Read<ProjectM.Behaviours.IsServantDecayingInstant>()
		ulong local154 = 0

		if ( != local154)
            goto INSN_180EAE0B0
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult49 = isServantDecayingInstant.Initialize()

		ProjectM.Behaviours.IsServantDecayingMonitor isServantDecayingMonitor = isServantDecayingInstant.Read<ProjectM.Behaviours.IsServantDecayingMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult50 = isServantDecayingMonitor.Tick()

		ProjectM.Behaviours.IsWithinRangeInstant isWithinRangeInstant = isServantDecayingMonitor.Read<ProjectM.Behaviours.IsWithinRangeInstant>()
		ulong local160 = 0

		if ( != local160)
            goto INSN_180EAE0D9
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult51 = isWithinRangeInstant.Initialize()

		ProjectM.Behaviours.IsWithinRangeMonitor isWithinRangeMonitor = isWithinRangeInstant.Read<ProjectM.Behaviours.IsWithinRangeMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult52 = isWithinRangeMonitor.Tick()

		ProjectM.Behaviours.ShouldCombatAreaRelocateInstant shouldCombatAreaRelocateInstant = isWithinRangeMonitor.Read<ProjectM.Behaviours.ShouldCombatAreaRelocateInstant>()
		ulong local166 = 0

		if ( != local166)
            goto INSN_180EAE102
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult53 = shouldCombatAreaRelocateInstant.Initialize()

		ProjectM.Behaviours.ShouldCombatAreaRelocateMonitor shouldCombatAreaRelocateMonitor = shouldCombatAreaRelocateInstant.Read<ProjectM.Behaviours.ShouldCombatAreaRelocateMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult54 = shouldCombatAreaRelocateMonitor.Tick()

		ProjectM.Behaviours.ShouldWanderWhenIdleInstant shouldWanderWhenIdleInstant = shouldCombatAreaRelocateMonitor.Read<ProjectM.Behaviours.ShouldWanderWhenIdleInstant>()
		ulong local172 = 0

		if ( != local172)
            goto INSN_180EAE12B
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult55 = shouldWanderWhenIdleInstant.Initialize()

		ProjectM.Behaviours.ShouldWanderWhenIdleMonitor shouldWanderWhenIdleMonitor = shouldWanderWhenIdleInstant.Read<ProjectM.Behaviours.ShouldWanderWhenIdleMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult56 = shouldWanderWhenIdleMonitor.Tick()

		ProjectM.Behaviours.TimePassedSinceInstant timePassedSinceInstant = shouldWanderWhenIdleMonitor.Read<ProjectM.Behaviours.TimePassedSinceInstant>()
		ulong local178 = 0

		if ( != local178)
            goto INSN_180EAE154
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult57 = timePassedSinceInstant.Initialize()

		ProjectM.Behaviours.TimePassedSinceMonitor timePassedSinceMonitor = timePassedSinceInstant.Read<ProjectM.Behaviours.TimePassedSinceMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult58 = timePassedSinceMonitor.Tick()

		ProjectM.Behaviours.TimePassedSinceBlackboardInstant timePassedSinceBlackboardInstant = timePassedSinceMonitor.Read<ProjectM.Behaviours.TimePassedSinceBlackboardInstant>()
		ulong local184 = 0

		if ( != local184)
            goto INSN_180EAE17D
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult59 = timePassedSinceBlackboardInstant.Initialize()

		ProjectM.Behaviours.TimePassedSinceBlackboardMonitor timePassedSinceBlackboardMonitor = timePassedSinceBlackboardInstant.Read<ProjectM.Behaviours.TimePassedSinceBlackboardMonitor>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult60 = timePassedSinceBlackboardMonitor.Tick()

		ProjectM.Behaviours.AlertAllies alertAllies = timePassedSinceBlackboardMonitor.Read<ProjectM.Behaviours.AlertAllies>()
		ulong local190 = 0

		if ( != local190)
            goto INSN_180EAE1A6
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult61 = alertAllies.Initialize()

		ProjectM.Behaviours.ApproachEntity approachEntity = alertAllies.Read<ProjectM.Behaviours.ApproachEntity>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult62 = approachEntity.Tick()

		ProjectM.Behaviours.ApproachPosition approachPosition = approachEntity.Read<ProjectM.Behaviours.ApproachPosition>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult63 = approachPosition.Tick()

		ProjectM.Behaviours.PatrolApproachPosition patrolApproachPosition = approachPosition.Read<ProjectM.Behaviours.PatrolApproachPosition>()

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult64 = patrolApproachPosition.Tick()

		ProjectM.Behaviours.AttackEntityCastOption attackEntityCastOption = patrolApproachPosition.Read<ProjectM.Behaviours.AttackEntityCastOption>()
		ulong local202 = 0

		if ( != local202)
            goto INSN_180EACB65
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult65 = attackEntityCastOption.Initialize()

		INSN_180EACB65:

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult66 = attackEntityCastOption.Tick()

		ProjectM.Behaviours.Bool_Set bool_Set = attackEntityCastOption.Read<ProjectM.Behaviours.Bool_Set>()
		ulong local206 = 0

		if ( != local206)
            goto INSN_180EAE1CF
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult67 = bool_Set.Initialize()

		ProjectM.Behaviours.ClearAggro clearAggro = bool_Set.Read<ProjectM.Behaviours.ClearAggro>()
		ulong local209 = 0

		if ( != local209)
            goto INSN_180EAE1F8
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult68 = clearAggro.Initialize()

		ProjectM.Behaviours.ClearEntity clearEntity = clearAggro.Read<ProjectM.Behaviours.ClearEntity>()
		ulong local212 = 0

		if ( != local212)
            goto INSN_180EAE221
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult69 = clearEntity.Initialize()

		ProjectM.Behaviours.CopyEntityReference copyEntityReference = clearEntity.Read<ProjectM.Behaviours.CopyEntityReference>()
		ulong local215 = 0

		if ( != local215)
            goto INSN_180EAE24A
        endif

		ProjectM.Behaviours.BehaviourTreeResult behaviourTreeResult70 = copyEntityReference.Initialize()



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreePartials
	System.Void GeneratedAbortion(ProjectM.Behaviours.BehaviourTreeBlob& treeBlob, ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context, ProjectM.Behaviours.BehaviourTreeJobData& jobData, ProjectM.Behaviours.NodeDataPtr nodeDataPtr)
		ProjectM.Behaviours.BehaviourTreeNodeType type = node.Type

		if (type > 95)

		    if (type > 107)

		        if (type == 134)

		            ProjectM.Behaviours.PrintExecutionTrace printExecutionTrace = .Read<ProjectM.Behaviours.PrintExecutionTrace>()

		            printExecutionTrace.Abort()
		            return
		        endif
                

		        if (type != 155)
                    goto INSN_180EAB897
                endif

		        ProjectM.Behaviours.TryFindServantRoamPath tryFindServantRoamPath = .Read<ProjectM.Behaviours.TryFindServantRoamPath>()

		        tryFindServantRoamPath.Abort()
		        return
		    endif
            

		    if (type != 106)
                goto INSN_180EAB6E9
            endif

		    ProjectM.Behaviours.FollowPath followPath = .Read<ProjectM.Behaviours.FollowPath>()

		    followPath.Abort()
		    return

		    INSN_180EAB6E9:

		    if (followPath != 107)
                goto INSN_180EAB897
            endif

		    ProjectM.Behaviours.GenericCombatMovement genericCombatMovement = .Read<ProjectM.Behaviours.GenericCombatMovement>()

		    genericCombatMovement.Abort()
		    return
		endif
        

		if (type <= 75)
            goto INSN_180EAB792
        endif

		if (type != 90)
            goto INSN_180EAB75A
        endif

		ProjectM.Behaviours.EvaluateCastOptions evaluateCastOptions = .Read<ProjectM.Behaviours.EvaluateCastOptions>()

		evaluateCastOptions.Abort()
		return

		INSN_180EAB75A:

		if (evaluateCastOptions != 95)
            goto INSN_180EAB897
        endif

		ProjectM.Behaviours.FindPathToPosition findPathToPosition = .Read<ProjectM.Behaviours.FindPathToPosition>()

		findPathToPosition.Abort()
		return

		INSN_180EAB792:

		if (findPathToPosition != 9)
            goto INSN_180EAB7C8
        endif

		ProjectM.Behaviours.Parallel parallel = .Read<ProjectM.Behaviours.Parallel>()
		System.Int64 local20 = 1
		ProjectM.Behaviours.PrivateField`1<System.Boolean> terminated = parallel.Terminated

		.WriteToBlackboard<System.Boolean>(terminated, local20) //(PrivateField`1 register, T value)
		return

		INSN_180EAB7C8:

		if (constant47 == 0)
            goto INSN_180EAB873
        endif

		if (constant47 == 0)
            goto INSN_180EAB844
        endif

		if (constant47 == 0)
            goto INSN_180EAB815
        endif

		if (constant47 != 1)
            goto INSN_180EAB897
        endif

		ProjectM.Behaviours.AttackEntityCastOption attackEntityCastOption = .Read<ProjectM.Behaviours.AttackEntityCastOption>()

		attackEntityCastOption.Cleanup()
		return

		INSN_180EAB815:

		ProjectM.Behaviours.PatrolApproachPosition patrolApproachPosition = .Read<ProjectM.Behaviours.PatrolApproachPosition>()

		patrolApproachPosition.Abort()
		return

		INSN_180EAB844:

		ProjectM.Behaviours.ApproachPosition approachPosition = .Read<ProjectM.Behaviours.ApproachPosition>()

		approachPosition.Cleanup()
		return

		INSN_180EAB873:

		ProjectM.Behaviours.ApproachEntity approachEntity = .Read<ProjectM.Behaviours.ApproachEntity>()

		approachEntity.Cleanup()

		INSN_180EAB897:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Behaviours.BehaviourTreePartials
	System.InvalidOperationException GetTriedToTickNonTickableNodeException(ProjectM.Behaviours.BehaviourTreeNode& node, ProjectM.Behaviours.BehaviourTreeExpansionContext& context)
		ProjectM.Behaviours.BehaviourTreeNodeType type = node.Type

		System.String string = System.String.Format("The behaviour tree action node {0} is not tickable but you still ended up trying to tick it! ", type) //(String format, Object arg0)
		Unity.Entities.Entity subject = context.Subject

		System.String string2 = .ToString()

		System.String string3 = System.String.Concat(string, "Make sure that your Initialize does not return BehaviourTreeResult.Running. If you recently made the node tickable, remember to regenerate behaviour code! Subject: ", string2) //(String str0, String str1, String str2)
		System.InvalidOperationException invalidOperationException = new System.InvalidOperationException()

		invalidOperationException..ctor(string3) //(String message)
		return invalidOperationException


