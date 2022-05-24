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
		File Offset 0x0455E0B0
		Ram Offset 0x18455ecb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: GetConstantName:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x0455E010
		Ram Offset 0x18455ec10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CreateStrings:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0455DF30
		Ram Offset 0x18455eb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: count
			Type: System.Int32
			Default Value: 