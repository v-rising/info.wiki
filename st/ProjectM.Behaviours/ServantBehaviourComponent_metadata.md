Type: ProjectM.ServantBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Field: MinDestinationWaitTime
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxDestinationWaitTime
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CFB980
		Ram Offset 0x180cfc580
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CFC110
		Ram Offset 0x180cfcd10
		Virtual Method Slot: 65535

	Method: FindWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CFBC40
		Ram Offset 0x180cfc840
		Virtual Method Slot: 65535

	Method: WalkToWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CFC690
		Ram Offset 0x180cfd290
		Virtual Method Slot: 65535

	Method: TeleportToWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CFC2D0
		Ram Offset 0x180cfced0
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
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
