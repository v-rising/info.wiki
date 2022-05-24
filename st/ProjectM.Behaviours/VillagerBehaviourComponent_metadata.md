Type: ProjectM.VillagerBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Nested Types:
		ProjectM.VillagerBehaviourComponent/FleeVariables

	Field: ReturnRange
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CoverTimeBeforeFlee
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: FleeOrReturnRange
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FleeData
		Type: ProjectM.VillagerBehaviourComponent/FleeVariables
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RegenerateHealthPercentage
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: RegenerateHealthFrequency
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MinCoverTime
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: MaxCoverTime
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MaxWanderDistanceFromHome
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: MinIdleChillTime
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: MaxIdleChillTime
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: CastOptionsPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x58
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B75060
		Ram Offset 0x180b75c60
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B77580
		Ram Offset 0x180b78180
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B77540
		Ram Offset 0x180b78140
		Virtual Method Slot: 65535

	Method: Combat:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B754C0
		Ram Offset 0x180b760c0
		Virtual Method Slot: 65535

	Method: TryTransitionToFlee:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B781D0
		Ram Offset 0x180b78dd0
		Virtual Method Slot: 65535

	Method: Return:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B778C0
		Ram Offset 0x180b784c0
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B76B70
		Ram Offset 0x180b77770
		Virtual Method Slot: 65535

	Method: Cover:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00B759D0
		Ram Offset 0x180b765d0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00B78600
		Ram Offset 0x180b79200
		Virtual Method Slot: 65535
