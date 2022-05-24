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
		File Offset 0x00E27560
		Ram Offset 0x180e28160
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E25890
		Ram Offset 0x180e26490
		Virtual Method Slot: 65535

	Method: get_NativeCount:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x00E27660
		Ram Offset 0x180e28260
		Virtual Method Slot: 65535

	Method: get_IsCreated:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00E27640
		Ram Offset 0x180e28240
		Virtual Method Slot: 65535

	Method: Add:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E253A0
		Ram Offset 0x180e25fa0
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
		File Offset 0x00E26790
		Ram Offset 0x180e27390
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
		File Offset 0x00E26920
		Ram Offset 0x180e27520
		Virtual Method Slot: 65535

		Parameter 0:
			Name: func
			Type: System.Func`3<TKey, TValue, System.Boolean>
			Default Value: 
	Method: Replace:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E26E90
		Ram Offset 0x180e27a90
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
		File Offset 0x00E259B0
		Ram Offset 0x180e265b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: act
			Type: System.Action`2<TKey, TValue>
			Default Value: 
	Method: Process:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E25ED0
		Ram Offset 0x180e26ad0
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
		File Offset 0x00E25610
		Ram Offset 0x180e26210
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
		File Offset 0x00E25860
		Ram Offset 0x180e26460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E26700
		Ram Offset 0x180e27300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00E255A0
		Ram Offset 0x180e261a0
		Virtual Method Slot: 65535

	Method: get_Map:
		Accessibility: Public
		Return Type: Unity.Collections.NativeMultiHashMap`2<TKey, TValue>
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 65535
