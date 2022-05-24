Type: Stunlock.Sequencer.GraphReader:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _Program
		Type: System.Void*
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <Position>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Position:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CEA270
		Ram Offset 0x180ceb470
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00E129A0
		Ram Offset 0x180e13ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x05E83610
		Ram Offset 0x185e84810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: programBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
		Parameter 1:
			Name: position
			Type: System.Int32
			Default Value: 0
	Method: Read:
		Accessibility: Public
		Return Type: T
		File Offset 0x028A8990
		Ram Offset 0x1828a9b90
		Virtual Method Slot: 65535
