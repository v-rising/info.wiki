Type: ProjectM.Behaviours.PrintExecutionTraceAuthoring:
	Base Class: 
		ProjectM.Behaviours.BehaviourTreeNodeAuthoring

	Interfaces:

	Field: Id
		Type: Unity.Collections.FixedString64
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PrintInitialize
		Type: System.Boolean
		Offset in Defining Type: 0x60
		Has Default: False

	Field: PrintTick
		Type: System.Boolean
		Offset in Defining Type: 0x61
		Has Default: False

	Field: PrintAbort
		Type: System.Boolean
		Offset in Defining Type: 0x62
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CF78C0
		Ram Offset 0x180cf84c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: id
			Type: Unity.Collections.FixedString64
			Default Value: 
		Parameter 1:
			Name: printInitialize
			Type: System.Boolean
			Default Value: True
		Parameter 2:
			Name: printTick
			Type: System.Boolean
			Default Value: True
		Parameter 3:
			Name: printAbort
			Type: System.Boolean
			Default Value: True
	Method: Serialize:
		Accessibility: Public
		Return Type: System.Byte[]
		File Offset 0x00CF7750
		Ram Offset 0x180cf8350
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: get_NodeType:
		Accessibility: Public
		Return Type: ProjectM.Behaviours.BehaviourTreeNodeType
		File Offset 0x00CF7960
		Ram Offset 0x180cf8560
		Virtual Method Slot: 5
