Type: StunShared.UI.MemoizedIntegerText:
	Base Class: 
		System.ValueType

	Interfaces:

	Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _LastNumber
		Type: System.Int32
		Offset in Defining Type: 0x4
		Has Default: False

	Field: _Text
		Type: System.String
		Offset in Defining Type: 0x8
		Has Default: False

	Method: get_Number:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D0F8A0
		Ram Offset 0x180d10aa0
		Virtual Method Slot: 65535

	Method: GetString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x025948C0
		Ram Offset 0x182595ac0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: number
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: formatString
			Type: System.String
			Default Value: 