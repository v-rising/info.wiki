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
		File Offset 0x02468FA0
		Ram Offset 0x18246a1a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02469730
		Ram Offset 0x18246a930
		Virtual Method Slot: 65535

	Method: FindWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02469260
		Ram Offset 0x18246a460
		Virtual Method Slot: 65535

	Method: WalkToWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02469CB0
		Ram Offset 0x18246aeb0
		Virtual Method Slot: 65535

	Method: TeleportToWorkstation:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x024698F0
		Ram Offset 0x18246aaf0
		Virtual Method Slot: 65535

	Method: Start:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
