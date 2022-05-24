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
		File Offset 0x02C59CC0
		Ram Offset 0x182c5aec0
		Virtual Method Slot: 4

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: set_Item:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C59E80
		Ram Offset 0x182c5b080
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
		File Offset 0x02C59750
		Ram Offset 0x182c5a950
		Virtual Method Slot: 27

	Method: get_Keys:
		Accessibility: Public
		Return Type: System.Collections.Generic.ICollection`1<TKey>
		File Offset 0x01D82970
		Ram Offset 0x181d83b70
		Virtual Method Slot: 6

	Method: get_Values:
		Accessibility: Public
		Return Type: System.Collections.Generic.ICollection`1<TValue>
		File Offset 0x017F9350
		Ram Offset 0x1817fa550
		Virtual Method Slot: 7

	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.get_IsReadOnly:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 13

	Method: System.Collections.IDictionary.get_Item:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x02C54810
		Ram Offset 0x182c55a10
		Virtual Method Slot: 21

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.IDictionary.set_Item:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C54FF0
		Ram Offset 0x182c561f0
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
		File Offset 0x00C74F60
		Ram Offset 0x180c76160
		Virtual Method Slot: 29

	Method: System.Collections.ICollection.get_SyncRoot:
		Accessibility: Private
		Return Type: System.Object
		File Offset 0x02C53EC0
		Ram Offset 0x182c550c0
		Virtual Method Slot: 28

	Method: get_DefaultConcurrencyLevel:
		Accessibility: Private
		Return Type: System.Int32
		File Offset 0x02C59BA0
		Ram Offset 0x182c5ada0
		Virtual Method Slot: 65535

	Method: IsValueWriteAtomic:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C50F00
		Ram Offset 0x182c52100
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02C58BA0
		Ram Offset 0x182c59da0
		Virtual Method Slot: 65535

	Method: InitializeFromCollection:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C507E0
		Ram Offset 0x182c519e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collection
			Type: System.Collections.Generic.IEnumerable`1<System.Collections.Generic.KeyValuePair`2<TKey, TValue>>
			Default Value: 
	Method: .ctor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x02C59030
		Ram Offset 0x182c5a230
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
		File Offset 0x02C571B0
		Ram Offset 0x182c583b0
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
		File Offset 0x02C4CEE0
		Ram Offset 0x182c4e0e0
		Virtual Method Slot: 8

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: TryRemove:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x02C58A20
		Ram Offset 0x182c59c20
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
		File Offset 0x02C583F0
		Ram Offset 0x182c595f0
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
		File Offset 0x02C572A0
		Ram Offset 0x182c584a0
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
		File Offset 0x02C4C7C0
		Ram Offset 0x182c4d9c0
		Virtual Method Slot: 15

	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C525F0
		Ram Offset 0x182c537f0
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
		File Offset 0x02C55730
		Ram Offset 0x182c56930
		Virtual Method Slot: 65535

	Method: CopyToPairs:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C4DAC0
		Ram Offset 0x182c4ecc0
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
		File Offset 0x02C4D2C0
		Ram Offset 0x182c4e4c0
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
		File Offset 0x02C4D410
		Ram Offset 0x182c4e610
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
		File Offset 0x02C4DC10
		Ram Offset 0x182c4ee10
		Virtual Method Slot: 19

	Method: TryAddInternal:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C55970
		Ram Offset 0x182c56b70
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
		File Offset 0x02C52E00
		Ram Offset 0x182c54000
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
		File Offset 0x02C53080
		Ram Offset 0x182c54280
		Virtual Method Slot: 10

		Parameter 0:
			Name: key
			Type: TKey
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Add:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C51F60
		Ram Offset 0x182c53160
		Virtual Method Slot: 14

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C52250
		Ram Offset 0x182c53450
		Virtual Method Slot: 16

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.Generic.ICollection<System.Collections.Generic.KeyValuePair<TKey,TValue>>.Remove:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C52BF0
		Ram Offset 0x182c53df0
		Virtual Method Slot: 18

		Parameter 0:
			Name: keyValuePair
			Type: System.Collections.Generic.KeyValuePair`2<TKey, TValue>
			Default Value: 
	Method: System.Collections.IEnumerable.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IEnumerator
		File Offset 0x02C55280
		Ram Offset 0x182c56480
		Virtual Method Slot: 20

	Method: System.Collections.IDictionary.Contains:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x02C541A0
		Ram Offset 0x182c553a0
		Virtual Method Slot: 23

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.IDictionary.GetEnumerator:
		Accessibility: Private
		Return Type: System.Collections.IDictionaryEnumerator
		File Offset 0x02C542C0
		Ram Offset 0x182c554c0
		Virtual Method Slot: 24

	Method: System.Collections.IDictionary.Remove:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C545A0
		Ram Offset 0x182c557a0
		Virtual Method Slot: 25

		Parameter 0:
			Name: key
			Type: System.Object
			Default Value: 
	Method: System.Collections.ICollection.CopyTo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C530C0
		Ram Offset 0x182c542c0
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
		File Offset 0x02C4F980
		Ram Offset 0x182c50b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tables
			Type: StunCore.Concurrency.ConcurrentDictionary`2/Tables<TKey, TValue>
			Default Value: 
	Method: GetBucketAndLockNo:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C4DBF0
		Ram Offset 0x182c4edf0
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
		File Offset 0x02C4C330
		Ram Offset 0x182c4d530
		Virtual Method Slot: 65535

		Parameter 0:
			Name: locksAcquired
			Type: System.Int32
			Default Value: 
	Method: AcquireLocks:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C4C520
		Ram Offset 0x182c4d720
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
		File Offset 0x02C51E00
		Ram Offset 0x182c53000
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
		File Offset 0x02C4DCA0
		Ram Offset 0x182c4eea0
		Virtual Method Slot: 65535

	Method: GetValues:
		Accessibility: Private
		Return Type: System.Collections.ObjectModel.ReadOnlyCollection`1<TValue>
		File Offset 0x02C4E560
		Ram Offset 0x182c4f760
		Virtual Method Slot: 65535

	Method: GetResource:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00D26780
		Ram Offset 0x180d27980
		Virtual Method Slot: 65535

		Parameter 0:
			Name: key
			Type: System.String
			Default Value: 
	Method: OnSerializing:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C51D80
		Ram Offset 0x182c52f80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: OnDeserialized:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C51980
		Ram Offset 0x182c52b80
		Virtual Method Slot: 65535

		Parameter 0:
			Name: context
			Type: System.Runtime.Serialization.StreamingContext
			Default Value: 
	Method: .cctor:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02C58AF0
		Ram Offset 0x182c59cf0
		Virtual Method Slot: 65535
