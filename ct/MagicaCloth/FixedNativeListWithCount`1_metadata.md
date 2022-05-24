Type: MagicaCloth.FixedNativeListWithCount`1:
	Base Class: 
		System.Object

	Interfaces:
		System.IDisposable

	Field: nativeList
		Type: Unity.Collections.NativeList`1<T>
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

	Field: indexDict
		Type: System.Collections.Generic.Dictionary`2<T,System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: countDict
		Type: System.Collections.Generic.Dictionary`2<T,System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: emptyElement
		Type: T
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E60230
		Ram Offset 0x183e61430
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E60060
		Ram Offset 0x183e61260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5FCC0
		Ram Offset 0x183e60ec0
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00C937D0
		Ram Offset 0x180c949d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E5F9D0
		Ram Offset 0x183e60bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E5FE70
		Ram Offset 0x183e61070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03E5FDC0
		Ram Offset 0x183e60fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: GetUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E5FDF0
		Ram Offset 0x183e60ff0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00D29A80
		Ram Offset 0x180d2ac80
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x03E60400
		Ram Offset 0x183e61600
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x03E60440
		Ram Offset 0x183e61640
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03E60460
		Ram Offset 0x183e61660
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
		File Offset 0x03E5FBF0
		Ram Offset 0x183e60df0
		Virtual Method Slot: 65535

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x03E60000
		Ram Offset 0x183e61200
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x03E60020
		Ram Offset 0x183e61220
		Virtual Method Slot: 65535
