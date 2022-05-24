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
		File Offset 0x027B64A0
		Ram Offset 0x1827b76a0
		Virtual Method Slot: 65535

	Method: InitializeState:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B65B0
		Ram Offset 0x1827b77b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: generatorState
			Type: System.Int32
			Default Value: 
	Method: NewId:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x027B6670
		Ram Offset 0x1827b7870
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B6530
		Ram Offset 0x1827b7730
		Virtual Method Slot: 4
