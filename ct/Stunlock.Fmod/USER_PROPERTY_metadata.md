Type: FMOD.Studio.USER_PROPERTY:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: name
		Type: FMOD.StringWrapper
		Offset in Defining Type: 0x0
		Has Default: False

	Field: type
		Type: FMOD.Studio.USER_PROPERTY_TYPE
		Offset in Defining Type: 0x8
		Has Default: False

	Field: value
		Type: FMOD.Studio.Union_IntBoolFloatString
		Offset in Defining Type: 0x10
		Has Default: False

	Method: intValue:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x05E8DFA0
		Ram Offset 0x185e8f1a0
		Virtual Method Slot: 65535

	Method: boolValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x05E8DF70
		Ram Offset 0x185e8f170
		Virtual Method Slot: 65535

	Method: floatValue:
		Accessibility: Public
		Return Type: System.Single
		File Offset 0x05E8DF80
		Ram Offset 0x185e8f180
		Virtual Method Slot: 65535

	Method: stringValue:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x05E8DFB0
		Ram Offset 0x185e8f1b0
		Virtual Method Slot: 65535
