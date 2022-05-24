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
		File Offset 0x00CE91B0
		Ram Offset 0x180ce9db0
		Virtual Method Slot: 5

		Parameter 0:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: Initialize:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CE9F20
		Ram Offset 0x180ceab20
		Virtual Method Slot: 65535

	Method: Idle:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CE9C20
		Ram Offset 0x180cea820
		Virtual Method Slot: 65535

	Method: Flee:
		Accessibility: Private
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeAuthoring
		File Offset 0x00CE9410
		Ram Offset 0x180cea010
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
