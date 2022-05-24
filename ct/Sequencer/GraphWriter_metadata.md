Type: Stunlock.Sequencer.GraphWriter:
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
		File Offset 0x05E83680
		Ram Offset 0x185e84880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: programBuffer
			Type: Unity.Collections.NativeArray`1<System.Byte>
			Default Value: 
	Method: Write:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x028A8D30
		Ram Offset 0x1828a9f30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 