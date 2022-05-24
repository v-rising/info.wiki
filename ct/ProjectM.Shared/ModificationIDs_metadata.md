Type: ProjectM.ModificationIDs:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: _ModificationIdGenerator
		Type: ProjectM.BurstableIdGenerator
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ModifiableIdGenerator
		Type: ProjectM.BurstableIdGenerator
		Offset in Defining Type: 0x8
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.ModificationIDs
		File Offset 0x03864AB0
		Ram Offset 0x183865cb0
		Virtual Method Slot: 65535

	Method: NewModificationId:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x03864B80
		Ram Offset 0x183865d80
		Virtual Method Slot: 65535

	Method: NewModifiableId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03864B70
		Ram Offset 0x183865d70
		Virtual Method Slot: 65535

	Method: GetGeneratorState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03864B00
		Ram Offset 0x183865d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationIdState
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: modifiableIdState
			Type: System.Int32
			Default Value: 
	Method: InitializeGeneratorState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03864B40
		Ram Offset 0x183865d40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: modificationIdGeneratorState
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: modifiableIdGenerator
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03864AF0
		Ram Offset 0x183865cf0
		Virtual Method Slot: 4
