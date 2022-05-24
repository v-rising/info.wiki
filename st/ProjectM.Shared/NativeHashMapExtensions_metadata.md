Type: NativeHashMapExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: GetUniqueKeyArray:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01F04350
		Ram Offset 0x181f04f50
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hashMap
			Type: Unity.Collections.NativeMultiHashMap`2<TKey, TValue>
			Default Value: 
		Parameter 1:
			Name: allocator
			Type: Unity.Collections.Allocator
			Default Value: 
		Parameter 2:
			Name: withDuplicates
			Type: Unity.Collections.NativeArray`1<TKey>
			Default Value: 
		Parameter 3:
			Name: uniques
			Type: System.Int32
			Default Value: 
	Method: GetValueOrDefault:
		Accessibility: Public
		Return Type: TValue
		File Offset 0x01F044D0
		Ram Offset 0x181f050d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: hashMap
			Type: Unity.Collections.NativeHashMap`2<TKey, TValue>
			Default Value: 
		Parameter 1:
			Name: key
			Type: TKey
			Default Value: 
		Parameter 2:
			Name: defaultValue
			Type: TValue
			Default Value: 