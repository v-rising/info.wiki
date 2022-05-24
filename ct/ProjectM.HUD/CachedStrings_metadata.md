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
		File Offset 0x02701F40
		Ram Offset 0x182703140
		Virtual Method Slot: 65535

	Method: Shield:
		Accessibility: Public
		Return Type: System.String
		File Offset 0x02701850
		Ram Offset 0x182702a50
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
		File Offset 0x02701690
		Ram Offset 0x182702890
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
		File Offset 0x02701310
		Ram Offset 0x182702510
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
		File Offset 0x02701D80
		Ram Offset 0x182702f80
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
		File Offset 0x02701BC0
		Ram Offset 0x182702dc0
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
		File Offset 0x02701A00
		Ram Offset 0x182702c00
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
		File Offset 0x02701150
		Ram Offset 0x182702350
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
		File Offset 0x027014D0
		Ram Offset 0x1827026d0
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
		File Offset 0x02700F80
		Ram Offset 0x182702180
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
		File Offset 0x01B9EFF0
		Ram Offset 0x181ba01f0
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