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
		File Offset 0x018A9330
		Ram Offset 0x1818a9f30
		Virtual Method Slot: 65535

	Method: set_Capacity:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x018A9340
		Ram Offset 0x1818a9f40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: get_Length:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04777800
		Ram Offset 0x184778400
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04777280
		Ram Offset 0x184777e80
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
		File Offset 0x047771E0
		Ram Offset 0x184777de0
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
		File Offset 0x04776EE0
		Ram Offset 0x184777ae0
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
		File Offset 0x04776960
		Ram Offset 0x184777560
		Virtual Method Slot: 4

	Method: Pop:
		Accessibility: Public
		Return Type: T
		File Offset 0x04776C60
		Ram Offset 0x184777860
		Virtual Method Slot: 65535

	Method: HeapifyTopToBottom:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04776B20
		Ram Offset 0x184777720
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
		File Offset 0x04776EF0
		Ram Offset 0x184777af0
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
		File Offset 0x04776A80
		Ram Offset 0x184777680
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 