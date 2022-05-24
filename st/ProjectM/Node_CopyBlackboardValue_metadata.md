Type: ProjectM.Sequencer.Node_CopyBlackboardValue:
	Base Class: 
		Stunlock.Sequencer.GraphNodeBase

	Interfaces:

	Field: _InputGuid
		Type: System.String
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _OutputGuid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _RegisterType
		Type: Stunlock.Sequencer.BlackboardRegisterType
		Offset in Defining Type: 0x20
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D12CE0
		Ram Offset 0x184d138e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: input
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: output
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: registerType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: IsNodeValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04D12C80
		Ram Offset 0x184d13880
		Virtual Method Slot: 5

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D129E0
		Ram Offset 0x184d135e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: blackboardBuilder
			Type: Stunlock.Sequencer.BlackboardBuilder
			Default Value: 
		Parameter 1:
			Name: graphWriter
			Type: Stunlock.Sequencer.GraphWriter
			Default Value: 
	Method: Function:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04D12B50
		Ram Offset 0x184d13750
		Virtual Method Slot: 65535

		Parameter 0:
			Name: graphReader
			Type: Stunlock.Sequencer.GraphReader
			Default Value: 
		Parameter 1:
			Name: blackboard
			Type: Stunlock.Sequencer.Blackboard
			Default Value: 