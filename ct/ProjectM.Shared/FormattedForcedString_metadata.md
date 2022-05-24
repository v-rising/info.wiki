Type: StunLocalization.FormattedForcedString:
	Base Class: 
		System.Object

	Interfaces:

	Field: <IsDirty>k__BackingField
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: _Keys
		Type: System.Collections.Generic.Dictionary`2<System.String,StunLocalization.LocalizedKeyValue>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _FormatString
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _Text
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_Text:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x029D6640
		Ram Offset 0x1829d7840
		Virtual Method Slot: 65535

	Method: get_FormatString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00C74570
		Ram Offset 0x180c75770
		Virtual Method Slot: 65535

	Method: set_FormatString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D6670
		Ram Offset 0x1829d7870
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsDirty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00C76A80
		Ram Offset 0x180c77c80
		Virtual Method Slot: 65535

	Method: set_IsDirty:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D20D20
		Ram Offset 0x180d21f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D64E0
		Ram Offset 0x1829d76e0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D6590
		Ram Offset 0x1829d7790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: formatString
			Type: System.String
			Default Value: 
	Method: RebuildText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D5C70
		Ram Offset 0x1829d6e70
		Virtual Method Slot: 65535

	Method: RemoveValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029D5F30
		Ram Offset 0x1829d7130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D6220
		Ram Offset 0x1829d7420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.String
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D6380
		Ram Offset 0x1829d7580
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.Int32
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D60C0
		Ram Offset 0x1829d72c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: System.Single
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0298F980
		Ram Offset 0x182990b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: newValue
			Type: T
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x029D5F90
		Ram Offset 0x1829d7190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 