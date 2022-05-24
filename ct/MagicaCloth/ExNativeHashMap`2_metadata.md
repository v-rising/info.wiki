Type: MagicaCloth.ExNativeHashMap`2:
	Base Class: 
		System.Object

	Interfaces:

	Field: nativeHashMap
		Type: Unity.Collections.NativeHashMap`2<TKey,TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useKeySet
		Type: System.Collections.Generic.HashSet`1<TKey>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: get_NativeCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Get:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`3<TKey, TValue, System.Boolean>
			Default Value: 
	Method: Replace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`3<TKey, TValue, System.Boolean>
			Default Value: 
		Parameter 1:
			Name: datafunc
			Type: System.Func`2<TValue, TValue>
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: get_Map:
		Accessibility: Public
		Return Type: Unity.Collections.NativeHashMap`2<TKey, TValue>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535

	Method: get_UseKeySet:
		Accessibility: Public
		Return Type: System.Collections.Generic.HashSet`1<TKey>
		File Offset 0x00000000
		Ram Offset 0x00000000
		Virtual Method Slot: 65535
