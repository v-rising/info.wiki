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
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE76E0
		Ram Offset 0x184ce82e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE6A10
		Ram Offset 0x184ce7610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
	Method: GrowArray:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04CE6C70
		Ram Offset 0x184ce7870
		Virtual Method Slot: 65535

	Method: RemoveAtSwapBack:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE7080
		Ram Offset 0x184ce7c80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: RemoveAtShift:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CE6E20
		Ram Offset 0x184ce7a20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023BE640
		Ram Offset 0x1823bf240
		Virtual Method Slot: 65535

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x04CE7470
		Ram Offset 0x184ce8070
		Virtual Method Slot: 65535
