Type: SerializeSharedComponentsJob


	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob
	System.Void Execute()
		ulong local2 = 0
		System.Int32 100 = 100
		System.Int32 2 = 2

		..ctor(100, 2) //(Int32 capacity, Allocator allocator)

		ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob.CombineSharedComponents()

		ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob.CombineSharedComponents()

		ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob.CombineSharedComponents()

		ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob.CombineSharedComponents()
		System.Int32 2 = 2

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays(100) //(Allocator allocator)

		System.Int32 length = .Length

		System.Int32 value = .Value

		..ctor()

		[instruction error - managed method being called is null]

		System.Int32 length2 = .Length

		if (length2 > 0)

		    Unity.Entities.TypeManager/TypeInfo typeInfo = Unity.Entities.TypeManager.GetTypeInfo()

		    System.Type type = typeInfo.Type

		    System.Int32 int32 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.SizeOf(type) //(Type type)

		    Unity.Assertions.Assert.IsTrue()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]
		    System.Boolean local28 =  != 0

		    type.Write(local28) //(Boolean value)

		    if ( != 0)
		        Unity.Entities.EntityManager entityManager = this.EntityManager

		        System.Object sharedComponentDataNonDefaultBoxed = UnsafeEntityManagerUtility.GetSharedComponentDataNonDefaultBoxed(entityManager, local28) //(EntityManager entityManager, Int32 sharedComponentIndex)

		        [instruction error - managed method being called is null]
		        System.Int32 objectOffset = Unity.Entities.TypeManager.ObjectOffset
		        objectOffset += sharedComponentDataNonDefaultBoxed

		        .WriteBytes()

		        Unity.Collections.LowLevel.Unsafe.UnsafeUtility.ReleaseGCObject()
		    endif
            
		    local2 += 1
		    local2 += 4

		    System.Int32 length3 = type.Length
		endif
        

		.set_Value()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SerializePersistenceSystemV2/SerializeSharedComponentsJob
	static System.Void CombineSharedComponents(Unity.Collections.NativeHashMap`2<System.Int32,System.Int32> combinedSharedComponentsToSerialize, Unity.Collections.NativeQueue`1<ProjectM.SerializePersistenceSystemV2/SharedComponentToSerialize> sharedComponentsToSerialize)
		ulong local2 = 0

		System.Boolean boolean = sharedComponentsToSerialize.TryDequeue(local2) //(T& item)

		if (boolean != False)

		    combinedSharedComponentsToSerialize.set_Item(local2, local2) //(TKey key, TValue value)

		    System.Boolean boolean2 = sharedComponentsToSerialize.TryDequeue(local2) //(T& item)

		    if (boolean2 == False)
		    endif
            
		    return


