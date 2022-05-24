Type: Stunlock.Sequencer.ConstantNameCache:
	Base Class: 
		System.Object

	Interfaces:

	Field: _CachedStrings
		Type: System.Collections.Generic.List`1<System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E83570
		Ram Offset 0x185e84770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: GetConstantName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E834D0
		Ram Offset 0x185e846d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CreateStrings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x05E833F0
		Ram Offset 0x185e845f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 