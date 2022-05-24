Type: MagicaCloth.ExNativeMultiHashMap`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: nativeMultiHashMap
		Type: Unity.Collections.NativeMultiHashMap`2<TKey,TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useKeyDict
		Type: System.Collections.Generic.Dictionary`2<TKey,System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D54EE0
		Ram Offset 0x181d560e0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D53210
		Ram Offset 0x181d54410
		Virtual Method Slot: 65535

	Method: get_NativeCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x01D54FE0
		Ram Offset 0x181d561e0
		Virtual Method Slot: 65535

	Method: get_IsCreated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D54FC0
		Ram Offset 0x181d561c0
		Virtual Method Slot: 65535

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D52D20
		Ram Offset 0x181d53f20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D54110
		Ram Offset 0x181d55310
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D542A0
		Ram Offset 0x181d554a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`3<TKey, TValue, System.Boolean>
			Default Value: 
	Method: Replace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D54810
		Ram Offset 0x181d55a10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`3<TKey, TValue, System.Boolean>
			Default Value: 
		Parameter 1:
			Name: datafunc
			Type: System.Func`2<TValue, TValue>
			Default Value: 
	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D53330
		Ram Offset 0x181d54530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`2<TKey, TValue>
			Default Value: 
	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D53850
		Ram Offset 0x181d54a50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: act
			Type: System.Action`1<TValue>
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D52F90
		Ram Offset 0x181d54190
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Contains:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01D531E0
		Ram Offset 0x181d543e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D54080
		Ram Offset 0x181d55280
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01D52F20
		Ram Offset 0x181d54120
		Virtual Method Slot: 65535

	Method: get_Map:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<TKey, TValue>
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 65535
