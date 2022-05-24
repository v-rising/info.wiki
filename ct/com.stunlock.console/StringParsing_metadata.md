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
		Offset in Defining Type: 0x89172
		Has Default: False

	Method: RegisterParseableType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E6B7D0
		Ram Offset 0x184e6c9d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tryParseDelegate
			Type: Engine.Console.StringParsing/TryParseDelegate`1<T>
			Default Value: 
	Method: RegisterParseableDecimalType:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04E6AAA0
		Ram Offset 0x184e6bca0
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
		File Offset 0x01D860E0
		Ram Offset 0x181d872e0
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
		File Offset 0x056CDC10
		Ram Offset 0x1856cee10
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
		File Offset 0x056CDA90
		Ram Offset 0x1856cec90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
	Method: IsParseableType:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04E6AA10
		Ram Offset 0x184e6bc10
		Virtual Method Slot: 65535

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x056CDD00
		Ram Offset 0x1856cef00
		Virtual Method Slot: 65535

	Method: TryParseNullable:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01D85550
		Ram Offset 0x181d86750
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
		File Offset 0x056CDBF0
		Ram Offset 0x1856cedf0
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
		File Offset 0x056CDB20
		Ram Offset 0x1856ced20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: s
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Boolean
			Default Value: 