Type: ProjectM.Network.SyncRangedByte:
	Base Class: 
		ProjectM.Network.SyncAttribute

	Interfaces:

	Field: _Min
		Type: System.Byte
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _Max
		Type: System.Byte
		Offset in Defining Type: 0x29
		Has Default: False

	Field: _OverflowHandling
		Type: ProjectM.Network.OverflowHandling
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C71FA0
		Ram Offset 0x181c72ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: min
			Type: System.Byte
			Default Value: 
		Parameter 1:
			Name: max
			Type: System.Byte
			Default Value: 
		Parameter 2:
			Name: overflowHandling
			Type: ProjectM.Network.OverflowHandling
			Default Value: 1
		Parameter 3:
			Name: fieldPostfix
			Type: System.String
			Default Value: 
		Parameter 4:
			Name: customSnapshotFieldName
			Type: System.String
			Default Value: 
	Method: GenerateSerializeCode:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C71F00
		Ram Offset 0x181c72b00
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
		File Offset 0x01C71E90
		Ram Offset 0x181c72a90
		Virtual Method Slot: 11

		Parameter 0:
			Name: segment
			Type: ProjectM.CodeGeneration.CodeSegment
			Default Value: 
		Parameter 1:
			Name: context
			Type: ProjectM.Network.GenerateFieldContextData
			Default Value: 