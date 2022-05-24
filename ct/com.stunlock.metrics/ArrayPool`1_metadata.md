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
		File Offset 0x00CCBA00
		Ram Offset 0x180cccc00
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039317E0
		Ram Offset 0x1839329e0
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
		File Offset 0x03931310
		Ram Offset 0x183932510
		Virtual Method Slot: 65535

	Method: IsValid:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x039312C0
		Ram Offset 0x1839324c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: IsValidIndex:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x03931280
		Ram Offset 0x183932480
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.UInt32
			Default Value: 
	Method: SetElementAt:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x039315C0
		Ram Offset 0x1839327c0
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
		File Offset 0x03931060
		Ram Offset 0x183932260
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
		File Offset 0x03930DC0
		Ram Offset 0x183931fc0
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
		File Offset 0x039316B0
		Ram Offset 0x1839328b0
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
		File Offset 0x03931350
		Ram Offset 0x183932550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: ReturnArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03931420
		Ram Offset 0x183932620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: StunMetrics.Collections.ArrayPool`1/PooledArrayEnumerator<T>
		File Offset 0x039311A0
		Ram Offset 0x1839323a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: arrayId
			Type: StunMetrics.DataId
			Default Value: 