Type: StunMetrics.Collections.ArrayPool`1:
	Base Class: 
		System.Object

	Interfaces:

	Nested Types:
		StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator

	Field: _MegaArray
		Type: T[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _SegmentSize
		Type: System.UInt32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _ArrayIds
		Type: StunMetrics.Collections.SafeIdCollection_RWLock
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
		File Offset 0x01E718B0
		Ram Offset 0x181e724b0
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
		File Offset 0x01E713E0
		Ram Offset 0x181e71fe0
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01E71390
		Ram Offset 0x181e71f90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: IsValidIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01E71350
		Ram Offset 0x181e71f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: SetElementAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E71690
		Ram Offset 0x181e72290
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 
		Parameter 2:
			Name: data
			Type: T
			Default Value: 
	Method: GetElementAt:
		Accessibility: Public
		Return Type: T
		File Offset 0x01E71100
		Ram Offset 0x181e71d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: CopyArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E70E60
		Ram Offset 0x181e71a60
		Virtual Method Slot: 65535

		Parameter 0:
			Name: sourceArrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: targetArrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: SortArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E71780
		Ram Offset 0x181e72380
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
		Parameter 1:
			Name: comparer
			Type: System.Collections.Generic.IComparer`1<T>
			Default Value: 
		Parameter 2:
			Name: start
			Type: System.UInt32
			Default Value: 
		Parameter 3:
			Name: length
			Type: System.UInt32
			Default Value: 
	Method: ResetArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E71420
		Ram Offset 0x181e72020
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ReturnArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01E714F0
		Ram Offset 0x181e720f0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T>
		File Offset 0x01E71240
		Ram Offset 0x181e71e40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 