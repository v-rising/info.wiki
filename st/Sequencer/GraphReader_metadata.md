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
		File Offset 0x00DBAF20
		Ram Offset 0x180dbbb20
		Virtual Method Slot: 65535

	Method: set_Position:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0236B8A0
		Ram Offset 0x18236c4a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0455E150
		Ram Offset 0x18455ed50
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
		File Offset 0x00E9A390
		Ram Offset 0x180e9af90
		Virtual Method Slot: 65535
