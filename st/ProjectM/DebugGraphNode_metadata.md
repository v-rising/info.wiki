Type: Stunlock.Sequencer.DebugGraphNode:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: GraphName
		Type: System.String
		Offset in Defining Type: 0x0
		Has Default: False

	Field: RegisterName
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Field: Type
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x10
		Has Default: False

	Field: BlackboardRegisterIndex
		Type: System.Int32
		Offset in Defining Type: 0x14
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01EBEE00
		Ram Offset 0x181ebfa00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphName
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: registerName
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
		Parameter 3:
			Name: blackboardRegisterIndex
			Type: System.Int32
			Default Value: 