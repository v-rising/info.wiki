Type: NativeHashMapExtensions


	Generated Pseudocode:

	Declaring Type: NativeHashMapExtensions
	static System.Void GetUniqueKeyArray(Unity.Collections.NativeMultiHashMap`2<TKey,TValue> hashMap, Unity.Collections.Allocator allocator, Unity.Collections.NativeArray`1<TKey>& withDuplicates, System.Int32& uniques)
		System.Int32 local4 = allocator.value__

		Unity.Collections.NativeArray`1<TKey> local5 = .GetKeyArray()
		withDuplicates.m_Buffer = constant4
		System.Int32 local7 = local5.m_Length



	Generated Pseudocode:

	Declaring Type: NativeHashMapExtensions
	static TValue GetValueOrDefault(Unity.Collections.NativeHashMap`2<TKey,TValue> hashMap, TKey key, TValue defaultValue)

		[instruction error - managed method being called is null]
		return local3


