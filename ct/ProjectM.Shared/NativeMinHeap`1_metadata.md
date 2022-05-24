Type: ProjectM.NativeMinHeap`1:
	Base Class: 
		System.ValueType

	Interfaces:
		System.IDisposable

	Nested Types:
		ProjectM.NativeMinHeap`1/Element
		ProjectM.NativeMinHeap`1/TreeData

	Field: _TreeData
		Type: System.Void*
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Heap
		Type: Unity.Collections.NativeArray`1<ProjectM.NativeMinHeap`1/Element<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Elements
		Type: Unity.Collections.NativeArray`1<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _FreeIndices
		Type: Unity.Collections.NativeArray`1<System.Int32>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _AllocatorLabel
		Type: Unity.Collections.Allocator
		Offset in Defining Type: 0x0
		Has Default: False

	Field: <Capacity>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Capacity:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00C94660
		Ram Offset 0x180c95860
		Virtual Method Slot: 65535

	Method: set_Capacity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00C94940
		Ram Offset 0x180c95b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01E71680
		Ram Offset 0x181e72880
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E71100
		Ram Offset 0x181e72300
		Virtual Method Slot: 65535

		Parameter 0:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
	Method: TryPopNewDataIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E71060
		Ram Offset 0x181e72260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeData
			Type: ProjectM.NativeMinHeap`1/TreeData<T>
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: PushFreeDataIndex:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E70D60
		Ram Offset 0x181e71f60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: treeData
			Type: ProjectM.NativeMinHeap`1/TreeData<T>
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Dispose:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E707E0
		Ram Offset 0x181e719e0
		Virtual Method Slot: 4

	Method: Pop:
		Accessibility: Public
		Return Type: T
		File Offset 0x01E70AE0
		Ram Offset 0x181e71ce0
		Virtual Method Slot: 65535

	Method: HeapifyTopToBottom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E709A0
		Ram Offset 0x181e71ba0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sizeOfTree
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: Push:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E70D70
		Ram Offset 0x181e71f70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: T
			Default Value: 
		Parameter 1:
			Name: weight
			Type: System.Single
			Default Value: 
	Method: HeapifyBottomToTop:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01E70900
		Ram Offset 0x181e71b00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 