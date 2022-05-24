Type: ProjectM.Network.SyncLong:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F82A0
		Ram Offset 0x1836f94a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F8220
		Ram Offset 0x1836f9420
		Virtual Method Slot: 10

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 
	Method: GenerateDeserializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036F81B0
		Ram Offset 0x1836f93b0
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 