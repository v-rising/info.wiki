Type: Engine.Console.StringParsing:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		Engine.Console.StringParsing/TryParseDelegate
		Engine.Console.StringParsing/TryParseDelegate`1
		Engine.Console.StringParsing/TryParseNumberDelegate
		Engine.Console.StringParsing/TryParseNumberDelegate`1
		Engine.Console.StringParsing/<>c__DisplayClass5_0`1
		Engine.Console.StringParsing/<>c__DisplayClass6_0`1

	Static Field: _TryParseDelegates
		Type: System.Collections.Generic.Dictionary`2<System.Type,Engine.Console.StringParsing/TryParseDelegate>
		Offset in Defining Type: 0x7517AD4
		Has Default: False

	Method: RegisterParseableType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033E74D0
		Ram Offset 0x1833e80d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tryParseDelegate
			Type: Engine.Console.StringParsing/TryParseDelegate`1<T>
			Default Value: 
	Method: RegisterParseableDecimalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033E61E0
		Ram Offset 0x1833e6de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tryParseDelegate
			Type: Engine.Console.StringParsing/TryParseNumberDelegate`1<T>
			Default Value: 
		Parameter 1:
			Name: style
			Type: System.Globalization.NumberStyles
			Default Value: 
	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033E95F0
		Ram Offset 0x1833ea1f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: TryParse:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03DE7520
		Ram Offset 0x183de8120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: t
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: s
			Type: System.String
			Default Value: 
		Parameter 2:
			Name: value
			Type: System.Object
			Default Value: 
	Method: IsParseableType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03DE73A0
		Ram Offset 0x183de7fa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsParseableType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033E6150
		Ram Offset 0x1833e6d50
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x03DE7610
		Ram Offset 0x183de8210
		Virtual Method Slot: 65535

	Method: TryParseNullable:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033E8A60
		Ram Offset 0x1833e9660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: result
			Type: System.Nullable`1<T>
			Default Value: 
	Method: TryParseString:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03DE7500
		Ram Offset 0x183de8100
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.String
			Default Value: 
	Method: TryParseBool:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03DE7430
		Ram Offset 0x183de8030
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 