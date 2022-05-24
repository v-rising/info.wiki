Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1:
	Base Class: 
		System.Object

	Interfaces:
		System.Collections.Generic.IEnumerable`1<T>
		System.Collections.IEnumerable
		System.Collections.ICollection

	Nested Types:
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment
		Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/<Enumerate>d__30

	Field: _crossSegmentLock
		Type: System.Object
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _tail
		Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _head
		Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: _serializationArray
		Type: T[]
		Offset in Defining Type: 0x0
		Has Default: False

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033AF400
		Ram Offset 0x1833b0600
		Virtual Method Slot: 65535

	Method: OnSerializing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033AE3E0
		Ram Offset 0x1833af5e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnSerialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x026FF2E0
		Ram Offset 0x1827004e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnDeserialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033AE390
		Ram Offset 0x1833af590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: InitializeFromCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033ADD40
		Ram Offset 0x1833aef40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: System.Collections.ICollection.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033AE700
		Ram Offset 0x1833af900
		Virtual Method Slot: 6

		Parameter 0:
			Name: array
			Type: System.Array
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: System.Collections.ICollection.get_IsSynchronized:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 9

	Method: System.Collections.ICollection.get_SyncRoot:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x033AE940
		Ram Offset 0x1833afb40
		Virtual Method Slot: 8

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x033AE9C0
		Ram Offset 0x1833afbc0
		Virtual Method Slot: 5

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x033AED40
		Ram Offset 0x1833aff40
		Virtual Method Slot: 10

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x033AF5E0
		Ram Offset 0x1833b07e0
		Virtual Method Slot: 7

	Method: GetCount:
		Accessibility: Private
		Return Type: System.Int64
		File Offset 0x033AD850
		Ram Offset 0x1833aea50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: head
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 1:
			Name: headHead
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tail
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 3:
			Name: tailTail
			Type: System.Int32
			Default Value: 
	Method: CopyTo:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033ACD20
		Ram Offset 0x1833adf20
		Virtual Method Slot: 11

		Parameter 0:
			Name: array
			Type: T[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<T>
		File Offset 0x033ADA40
		Ram Offset 0x1833aec40
		Virtual Method Slot: 4

	Method: SnapForObservation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033AE420
		Ram Offset 0x1833af620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: head
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 1:
			Name: headHead
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tail
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 3:
			Name: tailTail
			Type: System.Int32
			Default Value: 
	Method: GetItemWhenAvailable:
		Accessibility: Private
		Return Type: T
		File Offset 0x033ADC50
		Ram Offset 0x1833aee50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: segment
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 1:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: Enumerate:
		Accessibility: Private
		Return Type: System.Collections.Generic.IEnumerator`1<T>
		File Offset 0x033AD770
		Ram Offset 0x1833ae970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: head
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 1:
			Name: headHead
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: tail
			Type: Stunlock.Network.Steam.Wrapper.Extras.ConcurrentQueueCore`1/Segment<T>
			Default Value: 
		Parameter 3:
			Name: tailTail
			Type: System.Int32
			Default Value: 
	Method: RoundUpToPowerOf2:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02B5B6E0
		Ram Offset 0x182b5c8e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: Enqueue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x033AD4B0
		Ram Offset 0x1833ae6b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: EnqueueSlow:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x033AD030
		Ram Offset 0x1833ae230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: TryDequeue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x033AF370
		Ram Offset 0x1833b0570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: TryDequeueSlow:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x033AF010
		Ram Offset 0x1833b0210
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 