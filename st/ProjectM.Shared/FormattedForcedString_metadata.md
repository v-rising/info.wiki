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
		File Offset 0x04B19230
		Ram Offset 0x184b19e30
		Virtual Method Slot: 65535

	Method: get_FormatString:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00792F40
		Ram Offset 0x180793b40
		Virtual Method Slot: 65535

	Method: set_FormatString:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19260
		Ram Offset 0x184b19e60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
	Method: get_IsDirty:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00B5F2E0
		Ram Offset 0x180b5fee0
		Virtual Method Slot: 65535

	Method: set_IsDirty:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01D1B470
		Ram Offset 0x181d1c070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Boolean
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B190D0
		Ram Offset 0x184b19cd0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B19180
		Ram Offset 0x184b19d80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: formatString
			Type: System.String
			Default Value: 
	Method: RebuildText:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B18860
		Ram Offset 0x184b19460
		Virtual Method Slot: 65535

	Method: RemoveValue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B18B20
		Ram Offset 0x184b19720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
	Method: UpdateValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04B18E10
		Ram Offset 0x184b19a10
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
		File Offset 0x04B18F70
		Ram Offset 0x184b19b70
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
		File Offset 0x04B18CB0
		Ram Offset 0x184b198b0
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
		File Offset 0x01A4A7B0
		Ram Offset 0x181a4b3b0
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
		File Offset 0x04B18B80
		Ram Offset 0x184b19780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: newValue
			Type: StunLocalization.LocalizedKeyValue
			Default Value: 