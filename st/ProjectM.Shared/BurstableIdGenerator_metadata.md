Type: ProjectM.BurstableIdGenerator:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Field: _DataPtr
		Type: System.IntPtr
		Offset in Defining Type: 0x0
		Has Default: False

	Method: Create:
		Accessibility: Public
		Return Type: ProjectM.BurstableIdGenerator
		File Offset 0x00FB9C90
		Ram Offset 0x180fba890
		Virtual Method Slot: 65535

	Method: InitializeState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB9DA0
		Ram Offset 0x180fba9a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: generatorState
			Type: System.Int32
			Default Value: 
	Method: NewId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00FB9E60
		Ram Offset 0x180fbaa60
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FB9D20
		Ram Offset 0x180fba920
		Virtual Method Slot: 4
