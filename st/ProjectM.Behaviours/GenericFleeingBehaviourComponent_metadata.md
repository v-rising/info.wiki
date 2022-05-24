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
		File Offset 0x01049430
		Ram Offset 0x18104a030
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0104AC50
		Ram Offset 0x18104b850
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0104A410
		Ram Offset 0x18104b010
		Virtual Method Slot: 65535

	Method: Combat:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x010497B0
		Ram Offset 0x18104a3b0
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x01049970
		Ram Offset 0x18104a570
		Virtual Method Slot: 65535

	Method: RenewPath:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x0104AF20
		Ram Offset 0x18104bb20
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
		File Offset 0x0104B320
		Ram Offset 0x18104bf20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceEntity
			Type: System.String
			Default Value: 
	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0104B420
		Ram Offset 0x18104c020
		Virtual Method Slot: 65535
