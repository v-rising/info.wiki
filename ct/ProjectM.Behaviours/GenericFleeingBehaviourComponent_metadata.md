Type: ProjectM.GenericFleeingBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Field: TargetDistanceMin
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TargetDistanceMax
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MaxWanderDistanceFromHome
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UpdateFrequencyMin
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: UpdateFrequencyMax
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IdleChillTimeMin
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: IdleChillTimeMax
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: AlertAllies
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ForceAimInMoveDirection
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Field: CastOptionsPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x38
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02846630
		Ram Offset 0x182847830
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02847E50
		Ram Offset 0x182849050
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02847610
		Ram Offset 0x182848810
		Virtual Method Slot: 65535

	Method: Combat:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x028469B0
		Ram Offset 0x182847bb0
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02846B70
		Ram Offset 0x182847d70
		Virtual Method Slot: 65535

	Method: RenewPath:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02848120
		Ram Offset 0x182849320
		Virtual Method Slot: 65535

		Parameter 0:
			Name: minDistance
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: maxDistance
			Type: System.Single
			Default Value: 
	Method: TryGetAggroOrAlertTarget:
		Accessibility: Assembly
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02848520
		Ram Offset 0x182849720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceEntity
			Type: System.String
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02848620
		Ram Offset 0x182849820
		Virtual Method Slot: 65535
