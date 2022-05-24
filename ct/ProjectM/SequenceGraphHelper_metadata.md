Type: ProjectM.Sequencer.SequenceGraphHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: SocketTypeToShortString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03664F10
		Ram Offset 0x183666110
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: SocketTypeHelpString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03664D20
		Ram Offset 0x183665f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: NodeTypeToName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03664C70
		Ram Offset 0x183665e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.Sequencer.GraphFunction
			Default Value: 
	Method: ConvertCamelCase:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x03664800
		Ram Offset 0x183665a00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: preserveAcronyms
			Type: System.Boolean
			Default Value: True
	Method: GetColorByType:
		Accessibility: Public
		Return Type: UnityEngine.Color
		File Offset 0x03664A70
		Ram Offset 0x183665c70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 