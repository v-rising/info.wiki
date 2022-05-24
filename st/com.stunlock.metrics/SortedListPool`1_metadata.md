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
		File Offset 0x005DA200
		Ram Offset 0x1805dae00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CDBCB0
		Ram Offset 0x184cdc8b0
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
		File Offset 0x01E71320
		Ram Offset 0x181e71f20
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
		File Offset 0x04CDB4A0
		Ram Offset 0x184cdc0a0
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
		File Offset 0x04CDACF0
		Ram Offset 0x184cdb8f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: AddToArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CDA1C0
		Ram Offset 0x184cdadc0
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
		File Offset 0x04CDB000
		Ram Offset 0x184cdbc00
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
		File Offset 0x04CDA700
		Ram Offset 0x184cdb300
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
		File Offset 0x04CDA4F0
		Ram Offset 0x184cdb0f0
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
		File Offset 0x04CDBB00
		Ram Offset 0x184cdc700
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.SortedListPool`1/PooledArrayEnumerator<T>
		File Offset 0x04CDAE50
		Ram Offset 0x184cdba50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ReturnArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CDBC60
		Ram Offset 0x184cdc860
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x04CDB450
		Ram Offset 0x184cdc050
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: RemoveAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04CDB660
		Ram Offset 0x184cdc260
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
		File Offset 0x04CDAB90
		Ram Offset 0x184cdb790
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 