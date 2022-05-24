Type: Stunlock.Sequencer.StructList`1:
	Base Class: 
		System.Object

	Interfaces:

	Field: Values
		Type: T[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Count
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0363EE90
		Ram Offset 0x183640090
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0363E1C0
		Ram Offset 0x18363f3c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: GrowArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0363E420
		Ram Offset 0x18363f620
		Virtual Method Slot: 65535

	Method: RemoveAtSwapBack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0363E830
		Ram Offset 0x18363fa30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RemoveAtShift:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0363E5D0
		Ram Offset 0x18363f7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E146A0
		Ram Offset 0x180e158a0
		Virtual Method Slot: 65535

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x0363EC20
		Ram Offset 0x18363fe20
		Virtual Method Slot: 65535
