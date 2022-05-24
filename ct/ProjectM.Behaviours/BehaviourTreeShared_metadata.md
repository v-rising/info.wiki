Type: ProjectM.BehaviourTreeShared:
	Base Class: 
		System.Object

	Interfaces:

	Method: GenericIdleBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0269EAE0
		Ram Offset 0x18269fce0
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
		File Offset 0x02698980
		Ram Offset 0x182699b80
		Virtual Method Slot: 65535

	Method: GenericCombatBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026992C0
		Ram Offset 0x18269a4c0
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
		File Offset 0x02699BE0
		Ram Offset 0x18269ade0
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
		File Offset 0x02698350
		Ram Offset 0x182699550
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
		File Offset 0x026A00E0
		Ram Offset 0x1826a12e0
		Virtual Method Slot: 65535

	Method: GenericFollowBehaviour:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0269B1F0
		Ram Offset 0x18269c3f0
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
		File Offset 0x0269FC30
		Ram Offset 0x1826a0e30
		Virtual Method Slot: 65535

	Method: CreateAlertAlliesNode:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026986E0
		Ram Offset 0x1826998e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: alertAllies
			Type: System.Boolean
			Default Value: 
	Method: GlobalLogic:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026A0930
		Ram Offset 0x1826a1b30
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
		File Offset 0x026A5A70
		Ram Offset 0x1826a6c70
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
		File Offset 0x026A5A10
		Ram Offset 0x1826a6c10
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
		File Offset 0x026A54C0
		Ram Offset 0x1826a66c0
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
		File Offset 0x02697E90
		Ram Offset 0x182699090
		Virtual Method Slot: 65535

	Method: NoLineOfSightCombat:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026A1970
		Ram Offset 0x1826a2b70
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
		File Offset 0x026A4B90
		Ram Offset 0x1826a5d90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: maxExpansionsOverride
			Type: System.Int32
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026A4F10
		Ram Offset 0x1826a6110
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
		File Offset 0x026A4F00
		Ram Offset 0x1826a6100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: recalculationFrequency
			Type: System.Single
			Default Value: 
	Method: PathToTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026A4D50
		Ram Offset 0x1826a5f50
		Virtual Method Slot: 65535

	Method: PathAwayFromTargetPosition:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x026A4920
		Ram Offset 0x1826a5b20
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
		File Offset 0x026A5950
		Ram Offset 0x1826a6b50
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
		File Offset 0x02697C90
		Ram Offset 0x182698e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fleeImmediately
			Type: System.Boolean
			Default Value: 
		Parameter 1:
			Name: combatState
			Type: ProjectM.Behaviours.GenericEnemyState
			Default Value: 8