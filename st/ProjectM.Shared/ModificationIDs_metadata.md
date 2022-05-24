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
		File Offset 0x01D299F0
		Ram Offset 0x181d2a5f0
		Virtual Method Slot: 65535

	Method: NewModificationId:
		Accessibility: Public
		Return Type: ProjectM.ModificationId
		File Offset 0x01D29AC0
		Ram Offset 0x181d2a6c0
		Virtual Method Slot: 65535

	Method: NewModifiableId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01D29AB0
		Ram Offset 0x181d2a6b0
		Virtual Method Slot: 65535

	Method: GetGeneratorState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D29A40
		Ram Offset 0x181d2a640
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
		File Offset 0x01D29A80
		Ram Offset 0x181d2a680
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
		File Offset 0x01D29A30
		Ram Offset 0x181d2a630
		Virtual Method Slot: 4
