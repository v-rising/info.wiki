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
		File Offset 0x022B5B30
		Ram Offset 0x1822b6d30
		Virtual Method Slot: 65535

	Method: GetTypesWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x0194FFD0
		Ram Offset 0x1819511d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetTypesWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x022B5990
		Ram Offset 0x1822b6b90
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
		File Offset 0x0194FE70
		Ram Offset 0x181951070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetMethodsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.MethodInfo>
		File Offset 0x022B54A0
		Ram Offset 0x1822b66a0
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
		File Offset 0x0194FDC0
		Ram Offset 0x181950fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetFieldsWithAttribute:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Reflection.FieldInfo>
		File Offset 0x022B51E0
		Ram Offset 0x1822b63e0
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
		File Offset 0x0194FF20
		Ram Offset 0x181951120
		Virtual Method Slot: 65535

		Parameter 0:
			Name: cacheResult
			Type: System.Boolean
			Default Value: True
	Method: GetTypesDerivedFrom:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerable`1<System.Type>
		File Offset 0x022B5760
		Ram Offset 0x1822b6960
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
		File Offset 0x01950080
		Ram Offset 0x181951280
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
		File Offset 0x022B5EE0
		Ram Offset 0x1822b70e0
		Virtual Method Slot: 65535
