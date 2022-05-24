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
		File Offset 0x01C3F300
		Ram Offset 0x181c3ff00
		Virtual Method Slot: 65535

	Method: OnSerializing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3E2E0
		Ram Offset 0x181c3eee0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnSerialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00ED5010
		Ram Offset 0x180ed5c10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnDeserialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3E290
		Ram Offset 0x181c3ee90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: InitializeFromCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3DC40
		Ram Offset 0x181c3e840
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: System.Collections.Generic.IEnumerable`1<T>
			Default Value: 
	Method: System.Collections.ICollection.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3E600
		Ram Offset 0x181c3f200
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
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 9

	Method: System.Collections.ICollection.get_SyncRoot:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x01C3E840
		Ram Offset 0x181c3f440
		Virtual Method Slot: 8

	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x01C3E8C0
		Ram Offset 0x181c3f4c0
		Virtual Method Slot: 5

	Method: ToArray:
		Accessibility: Public
		Return Type: T[]
		File Offset 0x01C3EC40
		Ram Offset 0x181c3f840
		Virtual Method Slot: 10

	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x01C3F4E0
		Ram Offset 0x181c400e0
		Virtual Method Slot: 7

	Method: GetCount:
		Accessibility: Private
		Return Type: System.Int64
		File Offset 0x01C3D750
		Ram Offset 0x181c3e350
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
		File Offset 0x01C3CC20
		Ram Offset 0x181c3d820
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
		File Offset 0x01C3D940
		Ram Offset 0x181c3e540
		Virtual Method Slot: 4

	Method: SnapForObservation:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3E320
		Ram Offset 0x181c3ef20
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
		File Offset 0x01C3DB50
		Ram Offset 0x181c3e750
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
		File Offset 0x01C3D670
		Ram Offset 0x181c3e270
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
		File Offset 0x0114A650
		Ram Offset 0x18114b250
		Virtual Method Slot: 65535

		Parameter 0:
			Name: i
			Type: System.Int32
			Default Value: 
	Method: Enqueue:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01C3D3B0
		Ram Offset 0x181c3dfb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: EnqueueSlow:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x01C3CF30
		Ram Offset 0x181c3db30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 
	Method: TryDequeue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x01C3F270
		Ram Offset 0x181c3fe70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: result
			Type: T
			Default Value: 
	Method: TryDequeueSlow:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x01C3EF10
		Ram Offset 0x181c3fb10
		Virtual Method Slot: 65535

		Parameter 0:
			Name: item
			Type: T
			Default Value: 