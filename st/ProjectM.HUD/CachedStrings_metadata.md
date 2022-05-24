Type: CachedStrings:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		CachedStrings/<>c

	Static Field: _CachedStringShield
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _CachedStringPositive
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _CachedStringNegative
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _CachedStringStandard
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _CachedStringStandardN0
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: _CachedStringStandardExclamation
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x28
		Has Default: False

	Static Field: _CachedStringNegativeExclamation
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x30
		Has Default: False

	Static Field: _CachedStringOneDecimal
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x38
		Has Default: False

	Static Field: _CachedStringPercent
		Type: System.Collections.Generic.Dictionary`2<System.Int32,System.String>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED7C90
		Ram Offset 0x180ed8890
		Virtual Method Slot: 65535

	Method: Shield:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED75A0
		Ram Offset 0x180ed81a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: Positive:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED73E0
		Ram Offset 0x180ed7fe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: Negative:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED7060
		Ram Offset 0x180ed7c60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: Standard:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED7AD0
		Ram Offset 0x180ed86d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: StandardN0:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED7910
		Ram Offset 0x180ed8510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: StandardExclamation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED7750
		Ram Offset 0x180ed8350
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: NegativeExclamation:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED6EA0
		Ram Offset 0x180ed7aa0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: Percent:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED7220
		Ram Offset 0x180ed7e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: DecimalN1:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x00ED6CD0
		Ram Offset 0x180ed78d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Single
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: False
	Method: GetOrCache:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x046BF8D0
		Ram Offset 0x1846c04d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
		Parameter 1:
			Name: cacheIfMissing
			Type: System.Boolean
			Default Value: 
		Parameter 2:
			Name: cache
			Type: System.Collections.Generic.Dictionary`2<T, System.String>
			Default Value: 
		Parameter 3:
			Name: toString
			Type: System.Func`2<T, System.String>
			Default Value: 