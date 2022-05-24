Type: SlowTypeLookupForBuilds:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		SlowTypeLookupForBuilds/<>c
		SlowTypeLookupForBuilds/<>c__DisplayClass14_0
		SlowTypeLookupForBuilds/<>c__DisplayClass15_0`1

	Static Field: _AllDomainTypes
		Type: System.Collections.Generic.List`1<System.Type>
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: _CachedDerivedLookup
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>>
		Offset in Defining Type: 0x8
		Has Default: False

	Static Field: _CachedTypesWithAttribute
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Type>>
		Offset in Defining Type: 0x10
		Has Default: False

	Static Field: _CachedFieldsWithAttribute
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.FieldInfo>>
		Offset in Defining Type: 0x18
		Has Default: False

	Static Field: _CachedMethodsWithAttribute
		Type: System.Collections.Generic.Dictionary`2<System.Type,System.Collections.Generic.List`1<System.Reflection.MethodInfo>>
		Offset in Defining Type: 0x20
		Has Default: False

	Static Field: _Initialized
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: VerifyInitialized:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00BD23D0
		Ram Offset 0x180bd2fd0
		Virtual Method Slot: 65535

	Method: GetTypesWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x0200AC60
		Ram Offset 0x18200b860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetTypesWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00BD2230
		Ram Offset 0x180bd2e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetMethodsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>
		File Offset 0x0200AB00
		Ram Offset 0x18200b700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetMethodsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>
		File Offset 0x00BD1D40
		Ram Offset 0x180bd2940
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetFieldsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>
		File Offset 0x0200AA50
		Ram Offset 0x18200b650
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetFieldsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>
		File Offset 0x00BD1A80
		Ram Offset 0x180bd2680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetTypesDerivedFrom:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x0200ABB0
		Ram Offset 0x18200b7b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetTypesDerivedFrom:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x00BD2000
		Ram Offset 0x180bd2c00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: type
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetValuesWithAttribute:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerable`1<TValue>
		File Offset 0x0200AD10
		Ram Offset 0x18200b910
		Virtual Method Slot: 65535

		Parameter 0:
			Name: attributeType
			Type: System.Type
			Default Value: 
		Parameter 1:
			Name: allValues
			Type: System.Collections.Generic.IEnumerable`1<TValue>
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00BD2780
		Ram Offset 0x180bd3380
		Virtual Method Slot: 65535
