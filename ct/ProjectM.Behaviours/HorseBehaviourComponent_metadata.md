Type: ProjectM.HorseBehaviourComponent:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeComponent

	Interfaces:

	Field: FleeDistanceMin
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: FleeDistanceMax
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Method: BuildTree:
		Accessibility: Family
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x024568B0
		Ram Offset 0x182457ab0
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02457620
		Ram Offset 0x182458820
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02457320
		Ram Offset 0x182458520
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x02456B10
		Ram Offset 0x182457d10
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
