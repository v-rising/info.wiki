Type: MagicaCloth.FixedNativeList`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: nativeArray0
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeArray1
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: nativeLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: emptyStack
		Type: System.Collections.Generic.Queue`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useIndexSet
		Type: System.Collections.Generic.HashSet`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: useLength
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B6F90
		Ram Offset 0x1823b7b90
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B6280
		Ram Offset 0x1823b6e80
		Virtual Method Slot: 4

	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B55D0
		Ram Offset 0x1823b61d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B6A40
		Ram Offset 0x1823b7640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023B6580
		Ram Offset 0x1823b7180
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00830E00
		Ram Offset 0x180831a00
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B7690
		Ram Offset 0x1823b8290
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x023B7810
		Ram Offset 0x1823b8410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B7840
		Ram Offset 0x1823b8440
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: value
			Type: T
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B5E40
		Ram Offset 0x1823b6a40
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x00B5F7B0
		Ram Offset 0x180b603b0
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x023B6F70
		Ram Offset 0x1823b7b70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: SyncBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B6EB0
		Ram Offset 0x1823b7ab0
		Virtual Method Slot: 65535
