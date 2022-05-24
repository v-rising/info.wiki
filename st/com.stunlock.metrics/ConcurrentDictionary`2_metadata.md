Type: StunCore.Concurrency.ConcurrentDictionary`2:
	Base Class: 
		System.Object

	Interfaces:
		System.Collections.Generic.IDictionary`2<TKey,TValue>
		System.Collections.Generic.ICollection`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>>
		System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<TKey,TValue>>
		System.Collections.IEnumerable
		System.Collections.IDictionary
		System.Collections.ICollection

	Nested Types:
		StunCore.Concurrency.ConcurrentDictionary`2/Tables
		StunCore.Concurrency.ConcurrentDictionary`2/Node
		StunCore.Concurrency.ConcurrentDictionary`2/DictionaryEnumerator
		StunCore.Concurrency.ConcurrentDictionary`2/<GetEnumerator>d__66

	Field: m_tables
		Type: StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey,TValue>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_comparer
		Type: System.Collections.Generic.IEqualityComparer`1<TKey>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_growLockArray
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_budget
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_serializationArray
		Type: System.Collections.Generic.KeyValuePair`2<TKey,TValue>[]
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_serializationConcurrencyLevel
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Field: m_serializationCapacity
		Type: System.Int32
		Offset in Defining Type: 0x0
		Has Default: False

	Static Field: s_isValueWriteAtomic
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Method: get_Item:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x012EF250
		Ram Offset 0x1812efe50
		Virtual Method Slot: 4

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012EF3A0
		Ram Offset 0x1812effa0
		Virtual Method Slot: 5

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: get_Count:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x012EEED0
		Ram Offset 0x1812efad0
		Virtual Method Slot: 27

	Method: get_Keys:
		Accessibility: Public
		Return Type: System.Collections.Generic.ICollection`1<TKey>
		File Offset 0x012EF2D0
		Ram Offset 0x1812efed0
		Virtual Method Slot: 6

	Method: get_Values:
		Accessibility: Public
		Return Type: System.Collections.Generic.ICollection`1<TValue>
		File Offset 0x004C2A30
		Ram Offset 0x1804c3630
		Virtual Method Slot: 7

	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 13

	Method: System.Collections.IDictionary.get_Item:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x012EB8D0
		Ram Offset 0x1812ec4d0
		Virtual Method Slot: 21

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.IDictionary.set_Item:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EBE20
		Ram Offset 0x1812eca20
		Virtual Method Slot: 22

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
		Parameter 1:
			Name: value
			Type: System.Object
			Default Value: 
	Method: System.Collections.ICollection.get_IsSynchronized:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 29

	Method: System.Collections.ICollection.get_SyncRoot:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x012EB360
		Ram Offset 0x1812ebf60
		Virtual Method Slot: 28

	Method: get_DefaultConcurrencyLevel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x012EF1B0
		Ram Offset 0x1812efdb0
		Virtual Method Slot: 65535

	Method: IsValueWriteAtomic:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012E9490
		Ram Offset 0x1812ea090
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012EE6B0
		Ram Offset 0x1812ef2b0
		Virtual Method Slot: 65535

	Method: InitializeFromCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E8D70
		Ram Offset 0x1812e9970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<TKey, TValue>>
			Default Value: 
	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x012EEB40
		Ram Offset 0x1812ef740
		Virtual Method Slot: 65535

		Parameter 0:
			Name: concurrencyLevel
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: capacity
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: growLockArray
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: comparer
			Type: System.Collections.Generic.IEqualityComparer`1<TKey>
			Default Value: 
	Method: TryAdd:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012ED5B0
		Ram Offset 0x1812ee1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: ContainsKey:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012E6830
		Ram Offset 0x1812e7430
		Virtual Method Slot: 8

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: TryRemove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012EE530
		Ram Offset 0x1812ef130
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: TryRemoveInternal:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EDF90
		Ram Offset 0x1812eeb90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
		Parameter 2:
			Name: matchValue
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: oldValue
			Type: TValue
			Default Value: 
	Method: TryGetValue:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x012ED600
		Ram Offset 0x1812ee200
		Virtual Method Slot: 11

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: Clear:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x012E6370
		Ram Offset 0x1812e6f70
		Virtual Method Slot: 15

	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EA3C0
		Ram Offset 0x1812eafc0
		Virtual Method Slot: 17

		Parameter 0:
			Name: array
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: ToArray:
		Accessibility: Public
		Return Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>[]
		File Offset 0x012EC320
		Ram Offset 0x1812ecf20
		Virtual Method Slot: 65535

	Method: CopyToPairs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6FD0
		Ram Offset 0x1812e7bd0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CopyToEntries:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6A70
		Ram Offset 0x1812e7670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: System.Collections.DictionaryEntry[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: CopyToObjects:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6BC0
		Ram Offset 0x1812e77c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: array
			Type: System.Object[]
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GetEnumerator:
		Accessibility: Public
		Return Type: System.Collections.Generic.IEnumerator`1<System.Collections.Generic.KeyValuePair`2<TKey, TValue>>
		File Offset 0x012E7120
		Ram Offset 0x1812e7d20
		Virtual Method Slot: 19

	Method: TryAddInternal:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EC560
		Ram Offset 0x1812ed160
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
		Parameter 2:
			Name: updateIfExists
			Type: System.Boolean
			Default Value: 
		Parameter 3:
			Name: acquireLock
			Type: System.Boolean
			Default Value: 
		Parameter 4:
			Name: resultingValue
			Type: TValue
			Default Value: 
	Method: System.Collections.Generic.IDictionary<TKey,TValue>.Add:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EA7F0
		Ram Offset 0x1812eb3f0
		Virtual Method Slot: 9

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 1:
			Name: value
			Type: TValue
			Default Value: 
	Method: System.Collections.Generic.IDictionary<TKey,TValue>.Remove:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EA9B0
		Ram Offset 0x1812eb5b0
		Virtual Method Slot: 10

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Add:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E9EB0
		Ram Offset 0x1812eaab0
		Virtual Method Slot: 14

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EA020
		Ram Offset 0x1812eac20
		Virtual Method Slot: 16

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Remove:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EA6C0
		Ram Offset 0x1812eb2c0
		Virtual Method Slot: 18

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x012EC0B0
		Ram Offset 0x1812eccb0
		Virtual Method Slot: 20

	Method: System.Collections.IDictionary.Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x012EB4D0
		Ram Offset 0x1812ec0d0
		Virtual Method Slot: 23

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.IDictionary.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IDictionaryEnumerator
		File Offset 0x012EB5F0
		Ram Offset 0x1812ec1f0
		Virtual Method Slot: 24

	Method: System.Collections.IDictionary.Remove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EB7A0
		Ram Offset 0x1812ec3a0
		Virtual Method Slot: 25

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.ICollection.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EA9F0
		Ram Offset 0x1812eb5f0
		Virtual Method Slot: 26

		Parameter 0:
			Name: array
			Type: System.Array
			Default Value: 
		Parameter 1:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: GrowTable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E8250
		Ram Offset 0x1812e8e50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tables
			Type: StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey, TValue>
			Default Value: 
	Method: GetBucketAndLockNo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E7100
		Ram Offset 0x1812e7d00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hashcode
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: bucketNo
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: lockNo
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: bucketCount
			Type: System.Int32
			Default Value: 
		Parameter 4:
			Name: lockCount
			Type: System.Int32
			Default Value: 
	Method: AcquireAllLocks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6030
		Ram Offset 0x1812e6c30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: locksAcquired
			Type: System.Int32
			Default Value: 
	Method: AcquireLocks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E6220
		Ram Offset 0x1812e6e20
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromInclusive
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: toExclusive
			Type: System.Int32
			Default Value: 
		Parameter 2:
			Name: locksAcquired
			Type: System.Int32
			Default Value: 
	Method: ReleaseLocks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E9D50
		Ram Offset 0x1812ea950
		Virtual Method Slot: 65535

		Parameter 0:
			Name: fromInclusive
			Type: System.Int32
			Default Value: 
		Parameter 1:
			Name: toExclusive
			Type: System.Int32
			Default Value: 
	Method: GetKeys:
		Accessibility: Private
		Return Type: System.Collections.ObjectModel.ReadOnlyCollection`1<TKey>
		File Offset 0x012E71B0
		Ram Offset 0x1812e7db0
		Virtual Method Slot: 65535

	Method: GetValues:
		Accessibility: Private
		Return Type: System.Collections.ObjectModel.ReadOnlyCollection`1<TValue>
		File Offset 0x012E7840
		Ram Offset 0x1812e8440
		Virtual Method Slot: 65535

	Method: GetResource:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x0117E2A0
		Ram Offset 0x18117eea0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
	Method: OnSerializing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E9CD0
		Ram Offset 0x1812ea8d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnDeserialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012E9AD0
		Ram Offset 0x1812ea6d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x012EE600
		Ram Offset 0x1812ef200
		Virtual Method Slot: 65535
