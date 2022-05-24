Type: StunMetrics.Collections.SortedListPool`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Collections.SortedListPool`1/ArrayData
		StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator

	Field: _MegaArray
		Type: T[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SegmentSize
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _Arrays
		Type: StunMetrics.Collections.ReferencePool`1<StunMetrics.Collections.SortedListPool`1/ArrayData<T>>
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_ArrayInstanceLength:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03633460
		Ram Offset 0x183634660
		Virtual Method Slot: 65535

		Parameter 0:
			Name: segmentSize
			Type: System.UInt32
			Default Value: 
		Parameter 1:
			Name: segmentBufferCount
			Type: System.Int32
			Default Value: 
	Method: GetMegaArrayIndex:
		Accessibility: Private
		Return Type: System.UInt32
		File Offset 0x03632780
		Ram Offset 0x183633980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: NewArray:
		Accessibility: Public
		Return Type: StunMetrics.DataId
		File Offset 0x03632C50
		Ram Offset 0x183633e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sorter
			Type: System.Collections.Generic.IComparer`1<T>
			Default Value: 
		Parameter 1:
			Name: collisionAction
			Type: StunMetrics.Collections.CompareCollisionAction
			Default Value: 
	Method: GetCount:
		Accessibility: Public
		Return Type: System.UInt32
		File Offset 0x03632470
		Ram Offset 0x183633670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: AddToArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03631940
		Ram Offset 0x183632b40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: data
			Type: T
			Default Value: 
	Method: Insert:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x036327B0
		Ram Offset 0x1836339b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: targetSubArrayIndex
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: activeArraySize
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: data
			Type: T
			Default Value: 
	Method: CopyArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03631E80
		Ram Offset 0x183633080
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceArrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: targetArrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ChangeSorting:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03631C70
		Ram Offset 0x183632e70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: collisionAction
			Type: StunMetrics.Collections.CompareCollisionAction
			Default Value: 
		Parameter 2:
			Name: comparer
			Type: System.Collections.Generic.IComparer`1<T>
			Default Value: 
	Method: ResetArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x036332B0
		Ram Offset 0x1836344b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T>
		File Offset 0x036325D0
		Ram Offset 0x1836337d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ReturnArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03633410
		Ram Offset 0x183634610
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x03632C00
		Ram Offset 0x183633e00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: RemoveAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03632E10
		Ram Offset 0x183634010
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: GetArrayElement:
		Accessibility: Public
		Return Type: T
		File Offset 0x03632310
		Ram Offset 0x183633510
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 