Type: ProjectM.Sequencer.SequenceGraphHelper:
	Base Class: 
		System.Object

	Interfaces:

	Method: SocketTypeToShortString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC1550
		Ram Offset 0x184cc2150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: SocketTypeHelpString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC1360
		Ram Offset 0x184cc1f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 
	Method: NodeTypeToName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC12B0
		Ram Offset 0x184cc1eb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: ProjectM.Sequencer.GraphFunction
			Default Value: 
	Method: ConvertCamelCase:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x04CC0E40
		Ram Offset 0x184cc1a40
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
		File Offset 0x04CC10B0
		Ram Offset 0x184cc1cb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: socketType
			Type: Stunlock.Sequencer.BlackboardRegisterType
			Default Value: 