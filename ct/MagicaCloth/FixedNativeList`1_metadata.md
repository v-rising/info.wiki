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
		File Offset 0x03E653C0
		Ram Offset 0x183e665c0
		Virtual Method Slot: 65535

	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E62E50
		Ram Offset 0x183e64050
		Virtual Method Slot: 4

	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E610C0
		Ram Offset 0x183e622c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E64570
		Ram Offset 0x183e65770
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Exists:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03E63600
		Ram Offset 0x183e64800
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C76AB0
		Ram Offset 0x180c77cb0
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E66360
		Ram Offset 0x183e67560
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x03E667E0
		Ram Offset 0x183e679e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E66900
		Ram Offset 0x183e67b00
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
		File Offset 0x03E62470
		Ram Offset 0x183e63670
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x01BCB8C0
		Ram Offset 0x181bccac0
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x03E65160
		Ram Offset 0x183e66360
		Virtual Method Slot: 65535

		Parameter 0:
			Name: bufferIndex
			Type: System.Int32
			Default Value: 
	Method: SyncBuffer:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E64F20
		Ram Offset 0x183e66120
		Virtual Method Slot: 65535
