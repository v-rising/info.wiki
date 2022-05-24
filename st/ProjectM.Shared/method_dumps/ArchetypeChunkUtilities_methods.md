Type: ArchetypeChunkUtilities


	Generated Pseudocode:

	Declaring Type: ArchetypeChunkUtilities
	static System.Void DumpChunkFragmentation(Unity.Entities.EntityManager entityManager, System.Boolean extraDebugging)
		ulong local2 = 0

		ArchetypeChunkUtilities.AnalyzeChunkFragmentation()
		return



	Generated Pseudocode:

	Declaring Type: ArchetypeChunkUtilities
	static System.Void AnalyzeChunkFragmentation(Unity.Entities.EntityManager entityManager, System.Boolean logResult, System.Boolean extraDebugging, System.Int32& totalArchetypes, System.Int32& totalWastedChunks, System.Int32& totalChunks, System.Int32& chunksWithShared)
		ulong local7 = 0
		ulong local8 = 0
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()
		ulong local11 = 0

		stopwatch.Start()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.ArchetypeChunk> allChunks = stopwatch.GetAllChunks(local11) //(Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		totalArchetypes.m_value = local8

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (allChunks != 0)

		    System.Boolean boolean = System.RuntimeType.op_Inequality(local8, local8) //(RuntimeType left, RuntimeType right)

		    if (boolean != False)

		        System.Int32 length = .Length
		        length += local8

		        ArchetypeChunkUtilities.CalculateWastedChunksInArchetype()

		        .Clear()
		    endif
            

		    System.Void* unsafePtr = Unity.Collections.LowLevel.Unsafe.NativeListUnsafeUtility.GetUnsafePtr(local8) //(NativeList`1 list)
		endif
        

		.Add()
		local8 += 1
		local8 += 32

		System.Int32 length2 = .Length
		length2 += local8

		ArchetypeChunkUtilities.CalculateWastedChunksInArchetype()
		throw new System.MissingMethodException()

		.Dispose()

		.Dispose()

		if (local8 == 0)
            goto INSN_180FB1920
        endif
		System.Int64 local29 = 5
		System.Object[] local30 = new System.Object[5]

		if (local30 == 0)
            goto INSN_180FB176E
        endif

		if (local30 == 0)
            goto INSN_180FB194B
        endif

		INSN_180FB176E:
		local30[0] = local30

		if (local30 == 0)
            goto INSN_180FB17C0
        endif

		if (local30 == 0)
            goto INSN_180FB196B
        endif

		INSN_180FB17C0:
		local30[1] = local30

		if (local30 == 0)
            goto INSN_180FB1812
        endif

		if (local30 == 0)
            goto INSN_180FB198B
        endif

		INSN_180FB1812:
		local30[2] = local30

		if (constant73 == 0)
            goto INSN_180FB1862
        endif

		if (constant73 == 0)
            goto INSN_180FB19AB
        endif

		INSN_180FB1862:
		local30[3] = constant73

		System.TimeSpan elapsed = .Elapsed

		System.Double totalMilliseconds = .TotalMilliseconds

		if (local37 == 0)
            goto INSN_180FB18CA
        endif

		if (local37 == 0)
            goto INSN_180FB19CB
        endif

		INSN_180FB18CA:
		local30[4] = local37

		System.String string = System.String.Format("DumpChunkFragmentation totalArchetypes: {0} totalChunks: {1} totalWastedChunks: {2} sharedChunks: {3}. Took {4} ms.", local30) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)

		INSN_180FB1920:
		return
		throw new System.NullReferenceException()

		INSN_180FB194B:

		INSN_180FB196B:

		INSN_180FB198B:

		INSN_180FB19AB:

		INSN_180FB19CB:



	Generated Pseudocode:

	Declaring Type: ArchetypeChunkUtilities
	static System.Void CalculateWastedChunksInArchetype(Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<Unity.Entities.ArchetypeChunk> chunksInArchetype, Unity.Collections.NativeList`1<System.Int32> sameChunks, System.Boolean logResult, System.Boolean extraDebugging, System.Int32& wastedChunks, System.Int32& sharedChunks)
		ulong local7 = 0
		ulong local8 = 0

		T item = .Item
		  = .

		[instruction error - managed method being called is null]

		System.Int32 chunkCapacity = .ChunkCapacity

		T item2 = .Item
		  = .

		System.Int32 int32 = .NumSharedComponents()

		System.Int32 length = chunksInArchetype.Length

		if (length > 0)

		    Unity.Entities.ArchetypeChunk item3 = chunksInArchetype.Item

		    System.Int32 count = chunksInArchetype.Count
		    local8 += count
		    local8 += 1

		    System.Int32 length2 = chunksInArchetype.Length
		endif
        

		System.Int32 int322 = UnityEngine.Mathf.CeilToInt()

		System.Int32 length3 = chunksInArchetype.Length
		length3 -= int322

		if (length3 <= 0)
            goto INSN_180FB1E5B
        endif

		Unity.Entities.ArchetypeChunk item4 = chunksInArchetype.Item
		System.Int32 m_BatchStartEntityIndex = item4.m_BatchStartEntityIndex

		Unity.Entities.EntityTypeHandle entityTypeHandle = chunksInArchetype.GetEntityTypeHandle()
		System.Int32 local36 = entityTypeHandle.m_Length

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = chunksInArchetype.GetNativeArray()

		Unity.Entities.EntityManager/EntityManagerDebug debug = chunksInArchetype.Debug

		System.String entityInfo = debug.GetEntityInfo()
		System.Int64 local42 = 4
		System.Object[] local43 = new System.Object[4]

		System.Int32 length4 = chunksInArchetype.Length

		if (length4 == 0)
            goto INSN_180FB1D2A
        endif

		if (length4 == 0)
            goto INSN_180FB2191
        endif

		INSN_180FB1D2A:
		local43[0] = length4

		if (length4 == 0)
            goto INSN_180FB1D80
        endif

		if (length4 == 0)
            goto INSN_180FB21B1
        endif

		INSN_180FB1D80:
		local43[1] = length4

		if (local45 == 0)
            goto INSN_180FB1DCF
        endif

		if (local45 == 0)
            goto INSN_180FB21D1
        endif

		INSN_180FB1DCF:
		local43[2] = local45

		if (entityInfo == 0)
            goto INSN_180FB1E05
        endif

		if (local45 == 0)
            goto INSN_180FB21F1
        endif

		INSN_180FB1E05:
		local43[3] = entityInfo

		System.String string = System.String.Format("Archetype with wasted chunks! chunks: {0} wasted: {1} entities: {2}
        {3}", local43) //(String format, Object[] args)

		UnityEngine.Debug.Log(string) //(Object message)

		INSN_180FB1E5B:

		chunksInArchetype.Clear()

		System.Int32 length5 = chunksInArchetype.Length
		length5 += constant70
		local45.m_value = length5

		System.Int32 length6 = chunksInArchetype.Length

		if (length6 <= 0)
            goto INSN_180FB216E
        endif

		UnsafeChunkUtility.FindAllOfTheSameAsFirstChunk()
		ulong local52 = 0

		System.Int32 length7 = entityInfo.Length

		System.Int32 item5 = entityInfo.Item

		T item6 = entityInfo.Item
		  = .

		System.Int32 count2 = .Count
		local8 += count2

		chunksInArchetype.RemoveAtSwapBack(item5) //(Int32 index)

		System.Int32 int323 = UnityEngine.Mathf.CeilToInt()
		item5 = int323

		System.Int32 length8 = entityInfo.Length
		length8 -= item5

		if (chunkCapacity == 0)
            goto INSN_180FB214B
        endif

		if (length8 <= 0)
            goto INSN_180FB214B
        endif

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = entityInfo.GetEntityTypeHandle()
		System.Int32 local66 = entityTypeHandle2.m_Length

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = entityInfo.GetNativeArray()

		Unity.Entities.EntityManager/EntityManagerDebug debug2 = entityInfo.Debug

		System.String entityInfo2 = debug2.GetEntityInfo()
		System.Int64 local72 = 4
		System.Object[] local73 = new System.Object[4]

		System.Int32 length9 = entityInfo.Length
		length7 = length9
		length9 = length7
		local73[0] = length7
		length7 = length9
		length9 = length7
		local73[1] = length7
		local73[2] = local75
		local73[3] = entityInfo2

		System.String string2 = System.String.Format("Archetype with wasted chunks! chunks: {0} wasted: {1} entities: {2}
        {3}", local73) //(String format, Object[] args)

		UnityEngine.Debug.Log(string2) //(Object message)

		INSN_180FB214B:

		System.Int32 length10 = chunksInArchetype.Length

		if (length10 <= 0)
            goto INSN_180FB2166
        endif

		INSN_180FB2166:

		INSN_180FB216E:
		return

		INSN_180FB2191:

		INSN_180FB21B1:

		INSN_180FB21D1:

		INSN_180FB21F1:


