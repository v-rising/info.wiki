Type: ProjectM.Behaviours.FindPathAwayFromPositionAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: TargetDistanceRegister
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PositionRegister
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: PathRequestEntityRegister
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0283DF00
		Ram Offset 0x18283f100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: targetDistanceRegister
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: positionRegister
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: pathRequestEntityRegister
			Type: System.String
			Default Value: 
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x0283DDC0
		Ram Offset 0x18283efc0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x0283DFA0
		Ram Offset 0x18283f1a0
		Virtual Method Slot: 5
