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
		File Offset 0x023B5080
		Ram Offset 0x1823b5c80
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B4EB0
		Ram Offset 0x1823b5ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B4B10
		Ram Offset 0x1823b5710
		Virtual Method Slot: 4

	Method: SetEmptyElement:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019FFF60
		Ram Offset 0x181a00b60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: empty
			Type: T
			Default Value: 
	Method: Add:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B4820
		Ram Offset 0x1823b5420
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Remove:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B4CC0
		Ram Offset 0x1823b58c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: Exist:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x023B4C10
		Ram Offset 0x1823b5810
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: GetUseCount:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B4C40
		Ram Offset 0x1823b5840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: element
			Type: T
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x004BFA40
		Ram Offset 0x1804c0640
		Virtual Method Slot: 65535

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x023B5250
		Ram Offset 0x1823b5e50
		Virtual Method Slot: 65535

	Method: get_Item:
		Accessibility: Public
		Return Type: T
		File Offset 0x023B5290
		Ram Offset 0x1823b5e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x023B52B0
		Ram Offset 0x1823b5eb0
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
		File Offset 0x023B4A40
		Ram Offset 0x1823b5640
		Virtual Method Slot: 65535

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x023B4E50
		Ram Offset 0x1823b5a50
		Virtual Method Slot: 65535

	Method: ToJobArray:
		Accessibility: Public
		Return Type: Unity.Collections.NativeArray`1<T>
		File Offset 0x023B4E70
		Ram Offset 0x1823b5a70
		Virtual Method Slot: 65535
