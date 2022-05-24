Type: ProjectM.BehaviourTreeShared:
	Base Class: 
		System.Object

	Interfaces:

	Method: GenericIdleBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB5270
		Ram Offset 0x180eb5e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minIdleChillTime
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxIdleChillTime
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: maxWanderDistanceFromHome
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: regenerateHealthFrequency
			Type: System.Single
			Default Value: 
		Parameter 4:
			Name: regenerateHealthPercentage
			Type: System.Single
			Default Value: 
	Method: GenericAlertBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAF110
		Ram Offset 0x180eafd10
		Virtual Method Slot: 65535

	Method: GenericCombatBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAFA50
		Ram Offset 0x180eb0650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alertAllies
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: wallhack
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: leaveDelay_noAggro
			Type: System.Single
			Default Value: 
		Parameter 3:
			Name: relocationSettings
			Type: ProjectM.RelocationSettingsAsset
			Default Value: 
	Method: GenericCombatRelocateBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB0370
		Ram Offset 0x180eb0f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: relocationSettings
			Type: ProjectM.RelocationSettingsAsset
			Default Value: 
		Parameter 1:
			Name: alertAllies
			Type: System.Boolean
			Default Value: 
	Method: Combat:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAEAE0
		Ram Offset 0x180eaf6e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alertAllies
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: combatLoop
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
			Default Value: 
	Method: GenericReturnBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB6870
		Ram Offset 0x180eb7470
		Virtual Method Slot: 65535

	Method: GenericFollowBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB1980
		Ram Offset 0x180eb2580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: regenerateHealthFrequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: regenerateHealthPercentage
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: pathRecalculationFrequency
			Type: System.Single
			Default Value: 1
	Method: GenericImprisonedBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB63C0
		Ram Offset 0x180eb6fc0
		Virtual Method Slot: 65535

	Method: CreateAlertAlliesNode:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAEE70
		Ram Offset 0x180eafa70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alertAllies
			Type: System.Boolean
			Default Value: 
	Method: GlobalLogic:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB70C0
		Ram Offset 0x180eb7cc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: castOptionsPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 1:
			Name: implementsFollowState
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: implementsImprisonedState
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: forceAimInMoveDirection
			Type: System.Boolean
			Default Value: False
	Method: WithGlobalLogic:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBC200
		Ram Offset 0x180ebce00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localLogic
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
			Default Value: 
		Parameter 1:
			Name: castOptionPrefabGuid
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: implementsFollowState
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: implementsImprisonedState
			Type: System.Boolean
			Default Value: False
		Parameter 4:
			Name: forceAimInMoveDirection
			Type: System.Boolean
			Default Value: False
	Method: WithGlobalLogic:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBC1A0
		Ram Offset 0x180ebcda0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: localLogic
			Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
			Default Value: 
		Parameter 1:
			Name: implementsFollowState
			Type: System.Boolean
			Default Value: False
		Parameter 2:
			Name: implementsImprisonedState
			Type: System.Boolean
			Default Value: False
		Parameter 3:
			Name: forceAimInMoveDirection
			Type: System.Boolean
			Default Value: False
	Method: RegenerateHealth:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBBC50
		Ram Offset 0x180ebc850
		Virtual Method Slot: 65535

		Parameter 0:
			Name: regenerateHealthFrequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: regenerateHealthPercentage
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: regenerateHealthAbsoluteValue
			Type: System.Int32
			Default Value: 0
		Parameter 3:
			Name: useAbsoluteRegenerateHealthValue
			Type: System.Boolean
			Default Value: False
	Method: CheckInitialTransitionFromCombatConditions:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAE620
		Ram Offset 0x180eaf220
		Virtual Method Slot: 65535

	Method: NoLineOfSightCombat:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EB8100
		Ram Offset 0x180eb8d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: wallhack
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: noAggroReturnDelay
			Type: System.Single
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBB320
		Ram Offset 0x180ebbf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBB6A0
		Ram Offset 0x180ebc2a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recalculationFrequency
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBB690
		Ram Offset 0x180ebc290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recalculationFrequency
			Type: System.Single
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBB4E0
		Ram Offset 0x180ebc0e0
		Virtual Method Slot: 65535

	Method: PathAwayFromTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBB0B0
		Ram Offset 0x180ebbcb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minFleeDistanceFromTarget
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxFleeDistanceFromTarget
			Type: System.Single
			Default Value: 
	Method: SetFleeHealthPercentage:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EBC0E0
		Ram Offset 0x180ebcce0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minFleeHealthPercentage
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: maxFleeHealthPercentage
			Type: System.Int32
			Default Value: 
	Method: CheckFleeOrCombat:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00EAE420
		Ram Offset 0x180eaf020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fleeImmediately
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: combatState
			Type: ProjectM.Behaviours.GenericEnemyState
			Default Value: 8