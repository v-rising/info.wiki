Type: BakeStaticTileDataSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'TerrainTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._TerrainQuery = constant18
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 88 = 88
		ulong local4 = 0
		System.Int32 88 = 88
		ulong local6 = 0
		System.Int32 88 = 88
		ulong local8 = 0

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    ProjectM.TimerLogger timerLogger = ProjectM.TimerLogger.Timer()
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean = .HasComponent<ProjectM.Tiles.BakedCollisionTiles>()

		    if (boolean == False)

		        System.Int32 int32 = .CalculateEntityCount()

		        System.Int32 int322 = .CalculateEntityCount()

		        System.Int32 int323 = .CalculateEntityCount()

		        System.Int32 int324 = .CalculateEntityCount()

		        System.Int32 int325 = .CalculateEntityCount()

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        Unity.Transforms.LocalToWorld componentData = .GetComponentData<Unity.Transforms.LocalToWorld>()
		          = componentData.
		          = componentData.
		          = componentData.
		        ulong local47 = 0

		        ProjectM.TilePosition tilePosition = ProjectM.TilePosition.GetTilePosition()
		        ProjectM.Tiles.TileRotation tileRotation = tilePosition.TileRotation
		        ulong local51 = 0

		        System.Int32 int326 = .CalculateEntityCount()
		        ulong local55 = 0
		        System.Int32 3 = 3

		        ..ctor(int326, 3) //(Int32 initialCapacity, Allocator allocator)
		        ulong local56 = 0
		        System.Int32 3 = 3

		        ..ctor(int326, 3) //(Int32 initialCapacity, Allocator allocator)
		        ulong local57 = 0
		        System.Int32 3 = 3

		        ..ctor(int326, 3) //(Int32 initialCapacity, Allocator allocator)
		        ulong local58 = 0
		        System.Int32 3 = 3

		        ..ctor(int326, 3) //(Int32 capacity, Allocator allocator)

		        this.ProcessPaintedCollisionTiles()

		        Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		        .ScheduleTimeInitialize(this, local55) //(BakeStaticTileDataSystem componentSystem, <>c__DisplayClass7_1& displayClass)

		        base.CompleteDependency()
		        Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		        ulong local66 = 0

		        System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled != False)
		             += 8
		        endif
                
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		        Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		        System.Int64 local72 = 1
		        ulong local73 = 0
		        System.Int32 1 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (constant165 != 0)
                    goto INSN_1836ABDA3
                endif

		        if (local72 == 0)
                    goto INSN_1836AA2DD
                endif
		        System.UInt32 local75 = local72 - 1

		        INSN_1836AA2DD:

		        .WriteToDisplayClass(local55) //(<>c__DisplayClass7_1& displayClass)

		        Unity.Collections.NativeSortExtension.Sort<ProjectM.SortData>(local57) //(NativeList`1 list)

		        Unity.Collections.NativeArray`1<T> nativeArray2 = Unity.Collections.NativeList`1.op_Implicit(local55) //(NativeList`1 nativeList)

		        Unity.Collections.NativeArray`1<T> nativeArray3 = Unity.Collections.NativeList`1.op_Implicit(local55) //(NativeList`1 nativeList)

		        Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.BakedBoundsBlob> blobAssetReference = ProjectM.BakeStaticTileDataSystem.BakeBounds()

		        Unity.Entities.EntityManager entityManager3 = .EntityManager

		        System.Boolean boolean2 = .AddComponentData<ProjectM.Tiles.BakedCollisionTilesBoundsRef>()

		        Unity.Entities.EntityManager entityManager4 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedCollisionTiles> dynamicBuffer = .AddBuffer<ProjectM.Tiles.BakedCollisionTiles>()

		        System.Int32 length = .Length

		        .ResizeUninitialized(length) //(Int32 length)

		        System.Int32 length2 = .Length

		        if (local73 >= length2)
                    goto INSN_1836AA4BC
                endif

		        T item = .Item
		          = .

		        T item2 = .Item

		        .set_Item()
		        local73 += 1

		        INSN_1836AA4BC:

		        .Dispose()

		        .Dispose()

		        .Dispose()

		        .Dispose()

		        Unity.Entities.EntityManager entityManager5 = .EntityManager
		        System.Int64 local97 = 2
		        Unity.Entities.ComponentType[] local98 = new Unity.Entities.ComponentType[2]

		        System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		        local98[0] = componentType

		        System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TileCollisionTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		        local98[1] = componentType2

		        [instruction error - managed method being called is null]

		        .RemoveComponent<ProjectM.TileCollisionTag>()
		        ulong local109 = 0

		        System.Int32 int327 = .CalculateEntityCount()
		        ulong local113 = 0

		        ..ctor()
		        ulong local116 = 0

		        ..ctor()
		        ulong local119 = 0

		        ..ctor()
		        ulong local122 = 0
		        System.Int32 3 = 3

		        ..ctor(int327, 3) //(Int32 capacity, Allocator allocator)

		        [instruction error - managed method being called is null]

		        .ScheduleTimeInitialize()

		        .CompleteDependency()
		        ulong local128 = 0

		        System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		        if (jobCompilerEnabled2 == False)
                    goto INSN_1836AA7CE
                endif
		         += 8

		        INSN_1836AA7CE:
		        Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		        Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		        local75 += 1
		        ulong local134 = 0
		        System.Int32 1 = 1

		        Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		        if (local98 != 0)
                    goto INSN_1836ABDCB
                endif

		        if (local75 == 0)
                    goto INSN_1836AA886
                endif
		        System.UInt32 local136 = local75 - 1
		        local75 = local136
		        if ( == 0x533) local75 = local136

		        INSN_1836AA886:

		        [instruction error - managed method being called is null]

		        Unity.Collections.NativeSortExtension.Sort<ProjectM.SortData>(local119) //(NativeArray`1 array)

		        Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.BakedBoundsBlob> blobAssetReference2 = ProjectM.BakeStaticTileDataSystem.BakeBounds(local119, local113) //(NativeArray`1 sortDatas, NativeArray`1 bounds)

		        Unity.Entities.EntityManager entityManager6 = .EntityManager

		        System.Boolean boolean3 = .AddComponentData<ProjectM.Tiles.BakedLineOfSightTileDataBoundsRef>()

		        Unity.Entities.EntityManager entityManager7 = .EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.Tiles.BakedLineOfSightTiles> dynamicBuffer2 = .AddBuffer<ProjectM.Tiles.BakedLineOfSightTiles>()

		        .ResizeUninitialized(local109) //(Int32 length)

		        while (local134 < )
		            System.Int32 0 = 0
		            System.Int32 0 = 0

		            .set_Item()
		            local134 += 1
		        endwhile
                
		        throw new System.MissingMethodException()
		        throw new System.MissingMethodException()
		        throw new System.MissingMethodException()

		        .Dispose()

		        Unity.Entities.EntityManager entityManager8 = .EntityManager
		        System.Int64 local153 = 2
		        Unity.Entities.ComponentType[] local154 = new Unity.Entities.ComponentType[2]

		        System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Static' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		        local154[0] = componentType3

		        System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'TileLineOfSightTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		        Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		        local154[1] = componentType4

		        [instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	System.Void ProcessPaintedCollisionTiles(Unity.Entities.Entity terrainChunk, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<ProjectM.CollisionData>>> blobCache, Unity.Collections.NativeList`1<ProjectM.BoundsMinMax> bounds, Unity.Collections.NativeList`1<ProjectM.Tiles.BakedCollisionTiles> bakedData, Unity.Collections.NativeList`1<ProjectM.SortData> sortDatas)
		ulong local6 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.Terrain.PaintedTilesForBaking>(terrainChunk) //(Entity entity)

		if (boolean != False)
		    System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>> list = new System.Collections.Generic.List`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>>()

		    list..ctor()
		    ulong local11 = 0

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<ProjectM.Terrain.PaintedTilesForBaking> buffer = this.GetBuffer<ProjectM.Terrain.PaintedTilesForBaking>(local11) //(Entity entity)
		    ulong local14 = 0
		    ulong local15 = 0

		    list.Clear()
		    ulong local16 = 0
		    System.Int32 0 = 0
		    System.Int64 local17 = 10

		    System.Int32 int32 = ProjectM.Tiles.SpaceConversion.ChunkTileToIndex(local15, 0) //(Int32 x, Int32 y)

		    ProjectM.Terrain.PaintedTilesForBaking item = local15.Item

		    if (item != 0)

		        list.Add()
		    endif
            
		    local15 += 1

		    if (item == 0)
		        local16 += 1

		        if ( == local17)
                    goto INSN_1836AC3EE
                endif
		        System.Func`2<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>,Unity.Mathematics.int2> <>9__8_0 = ProjectM.BakeStaticTileDataSystem/<>c.<>9__8_0

		        if (<>9__8_0 != 0)
                    goto INSN_1836AC303
                endif
		        ProjectM.BakeStaticTileDataSystem/<>c <>c = ProjectM.BakeStaticTileDataSystem/<>c.<>9
		        System.Func`2<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>,Unity.Mathematics.int2> func = new System.Func`2<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>,Unity.Mathematics.int2>()

		        func..ctor(<>c, {'<ProcessPaintedCollisionTiles>b__8_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 8
		        ProjectM.BakeStaticTileDataSystem/<>c.<>9 = func

		        INSN_1836AC303:

		        ProjectM.BoundsMinMax boundsForTiles = ProjectM.Tiles.TileDatasComponent.GetBoundsForTiles<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>>()
		        Unity.Mathematics.int2 zero = Unity.Mathematics.int2.zero

		        System.Int32 length = .Length

		        .Add()

		        .Add()

		        ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.CollisionData>[] dataStructArray = list.ToArray()

		        if (dataStructArray == 0)
                    goto INSN_1836AC3A4
                endif
		        System.Int32 length2 = dataStructArray.Length

		        if (length2 == 0)
                    goto INSN_1836AC3A4
                endif

		        INSN_1836AC3A4:
		        System.Int32 length3 = dataStructArray.Length
		        ulong local31 = 0

		        Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> orCacheTileDatas = ProjectM.BakeStaticTileDataSystem.GetOrCacheTileDatas<ProjectM.CollisionData>()

		        local31.Add()

		        INSN_1836AC3EE:
		        local15 += 10
		    endwhile
            
		    goto INSN_1836AC443
            
		    local14 += 10
		endif
        
		return

		INSN_1836AC443:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> GetOrCacheTileDatas(System.Nullable`1<ProjectM.PrefabGUID> prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>> tileDataBlobCache, ProjectM.Tiles.TileDatas`1<T>& tileDatas)

		System.Void* unsafePtr = tileDatas.GetUnsafePtr()
		  = tileDatas.
		  = tileDatas.
		return unsafePtr



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>> GetOrCacheTileDatas(System.Nullable`1<ProjectM.PrefabGUID> prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas`1<T>>> tileDataBlobCache, System.Void* tileDatasPtr, System.Int32 tileDataLength)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local5 = 0

		if ( != local5)

		    ProjectM.PrefabGUID value = .Value
		    System.Int32 local7 = value.GuidHash

		    [instruction error - managed method being called is null]

		    if (value == 0)
                goto INSN_181C6F136
            endif
		else

		    INSN_181C6F136:
		    System.Int32 3 = 3

		    ..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)
		      = local5.

		    T t = .ConstructRoot()

		    [instruction error - managed method being called is null]

		    if (local4 < )
		          = .

		        [instruction error - managed method being called is null]
		          = .
		        t. = t
		        local4 += 1
		    endif
            
		      = .

		    [instruction error - managed method being called is null]

		    if ( == 0)
                goto INSN_181C6F226
            endif

		    ProjectM.PrefabGUID value2 = .Value
		    System.Int32 local13 = value2.GuidHash

		    [instruction error - managed method being called is null]

		    INSN_181C6F226:

		    .Dispose()

		    if (local14 != 0)
                goto INSN_181C6F274
            endif
		endif
        
		return t

		INSN_181C6F274:



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>> GetOrCacheTileDatas2dArray(System.Nullable`1<ProjectM.PrefabGUID> prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>> tileDataBlobCache, ProjectM.Tiles.TileDatas2dArray`1<T>& tileDatas)
		  = tileDatas.

		System.Void* unsafePtr = tileDatas.GetUnsafePtr()

		System.Void* unsafePtr2 = tileDatas.GetUnsafePtr()
		  = tileDatas.
		  = tileDatas.
		return unsafePtr2



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>> GetOrCacheTileDatas2dArray(System.Nullable`1<ProjectM.PrefabGUID> prefabGuid, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.TileDatas2dArray`1<T>>> tileDataBlobCache, ProjectM.BoundsMinMax localBounds, System.Void* tileDatasPtr, System.Void* tileDatasExistsPtr, System.Int32 tileDataLength)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0

		if ( != local7)

		    ProjectM.PrefabGUID value = .Value
		    System.Int32 local9 = value.GuidHash

		    [instruction error - managed method being called is null]

		    if (value == 0)
                goto INSN_181C6ED58
            endif
		else

		    INSN_181C6ED58:
		    System.Int32 3 = 3

		    ..ctor(3, 0x10000) //(Allocator allocator, Int32 chunkSize)
		      = local7.

		    T t = .ConstructRoot()
		    t. = constant19

		    Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray = .Allocate<System.Boolean>()

		    while (local6 < )
		          = blobBuilderArray.

		        T item = .Item
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		          = .
		        item. = constant27
		        item. = 
		        item. = constant27
		        item. = 
		        item. = constant27
		        item. = 
		        item. = constant27
		        item. = 
		        item. = constant27
		        item. = 
		        local6 += 1
		    endwhile
            

		    Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray2 = .Allocate<System.Boolean>(local7, local6) //(BlobArray`1& ptr, Int32 length)

		    while (local6 < )

		        System.Boolean item2 = .Item

		        System.Boolean boolean = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.ReadArrayElement<System.Boolean>()
		        item2.m_value = boolean
		        local6 += 1
		    endwhile
            
		      = boolean.

		    System.Boolean boolean2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.ReadArrayElement<System.Boolean>(4) //(Void* source, Int32 index)

		    if ( == 0)
                goto INSN_181C6EF87
            endif

		    ProjectM.PrefabGUID value2 = .Value
		    System.Int32 local23 = value2.GuidHash

		    [instruction error - managed method being called is null]

		    INSN_181C6EF87:

		    .Dispose()

		    if (local24 != 0)
                goto INSN_181C6EFCF
            endif
		endif
        
		return boolean2

		INSN_181C6EFCF:



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.BakedBoundsBlob> BakeBounds(Unity.Collections.NativeArray`1<ProjectM.SortData> sortDatas, Unity.Collections.NativeArray`1<ProjectM.BoundsMinMax> bounds)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 3 = 3
		System.Int64 local6 = 0x10000

		..ctor(3, local6) //(Allocator allocator, Int32 chunkSize)

		ProjectM.Tiles.BakedBoundsBlob bakedBoundsBlob = .ConstructRoot<ProjectM.Tiles.BakedBoundsBlob>()
		System.Int32 m_Length = sortDatas.m_Length

		Unity.Entities.BlobBuilderArray`1<ProjectM.BoundsMinMax> blobBuilderArray = .Allocate<ProjectM.BoundsMinMax>()
		System.Int64 local12 = 255

		while (local4 < m_Length)
		    System.Int32 0 = 0

		    if (constant16 != local12)

		        if (local12 != 255)

		            if (local12 != 0)

		                if (local12 != 1)

		                    if (local12 == 2)
		                        bakedBoundsBlob.LayersLocation.PropStart = local4
		                        bakedBoundsBlob.LayersLocation.PropCount = local4
		                    else
		                        bakedBoundsBlob.LayersLocation.FloorStart = local4
		                        bakedBoundsBlob.LayersLocation.FloorCount = local4
		                    else
		                        bakedBoundsBlob.LayersLocation.TerrainStart = local4
		                        bakedBoundsBlob.LayersLocation.TerrainCount = local4
		                    else
		                        bakedBoundsBlob.LayersLocation = local4
		                        bakedBoundsBlob.LayersLocation.AbyssCount = local4
		                    endif
                            
		                endif
                        

		                ProjectM.BoundsMinMax item = .Item
		                 += constant23
		                item.Min = constant14
		                local4 += 1
		                local4 += 1
		            endwhile
                    

		            if (local12 == 255)
                        goto INSN_1836A8FF7
                    endif

		            if (local12 == 0)
                        goto INSN_1836A8FEE
                    endif

		            if (local12 == 1)
                        goto INSN_1836A8FE5
                    endif

		            if (local12 != 2)
                        goto INSN_1836A8FFE
                    endif
		            bakedBoundsBlob.LayersLocation.PropStart = local4
		            bakedBoundsBlob.LayersLocation.PropCount = local4

		            INSN_1836A8FE5:
		            bakedBoundsBlob.LayersLocation.FloorStart = local4
		            bakedBoundsBlob.LayersLocation.FloorCount = local4

		            INSN_1836A8FEE:
		            bakedBoundsBlob.LayersLocation.TerrainStart = local4
		            bakedBoundsBlob.LayersLocation.TerrainCount = local4

		            INSN_1836A8FF7:
		            bakedBoundsBlob.LayersLocation = local4
		            bakedBoundsBlob.LayersLocation.AbyssCount = local4

		            INSN_1836A8FFE:

		            Unity.Entities.BlobAssetReference`1<ProjectM.Tiles.BakedBoundsBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.Tiles.BakedBoundsBlob>()

		            .Dispose()

		            if (local18 != 0)
                        goto INSN_1836A9060
                    endif
		            return blobAssetReference

		            INSN_1836A9060:



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void SaveLayerInArray(ProjectM.Tiles.TileModelLayerEnum layer, System.Int32 start, System.Int32 count, ProjectM.Tiles.TileModelLayerArrayInfo& data)

		if (layer != constant1)

		    if (layer != constant2)

		        if (layer != constant3)

		            if (layer == constant4)
		                data.PropStart = start
		                data.PropCount = count
		                return
		            endif
                    
		            data.FloorStart = start
		            data.FloorCount = count
		            return
		        endif
                
		        data.TerrainStart = start
		        data.TerrainCount = count
		        return
		    endif
            
		    data.AbyssStart = start
		    data.AbyssCount = count
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.BakeStaticTileDataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant20
		this._TileCollisionQuery = constant21
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant31 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant31' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.BakeStaticTileDataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant33
		this._LineOfSightQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local18 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local18, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant44 = 1
		ulong local22 = 0
		ulong local23 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant44' (constant value of type System.UInt16)}, local22, local23) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.BakeStaticTileDataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob2_From()
		this.<>OnUpdate_LambdaJob2_entityQuery = constant46
		this._PlacementQuery = constant47
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		System.Int32 constant57 = 1
		ulong local33 = 0
		ulong local34 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant57' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.BakeStaticTileDataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob3_From()
		this.<>OnUpdate_LambdaJob3_entityQuery = constant59
		this._PathfindingQuery = constant60
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		System.Int32 constant70 = 1
		ulong local44 = 0
		ulong local45 = 0

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant70' (constant value of type System.UInt16)}, local44, local45) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.BakeStaticTileDataSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob4_From()
		this.<>OnUpdate_LambdaJob4_entityQuery = constant72
		this._SurfaceFluffQuery = constant73
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local51 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local51, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.BakeStaticTileDataSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		System.Int32 constant83 = 1
		ulong local55 = 0
		ulong local56 = 0

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant83' (constant value of type System.UInt16)}, local55, local56) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Static>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileCollisionTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Static>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileLineOfSightTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)

		if (constant1 == 0)
		endif
        
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Static>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePlacementTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileRestrictionAreaTag>()
		local9[0] = componentType5
		entityQueryDesc.None = local9
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Static>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePathfindingTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Static>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileSurfaceFluffTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 8

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000029$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_00000032$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_0000003B$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_00000044$BurstDirectCall()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BakeStaticTileDataSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_0000004D$BurstDirectCall()
		return


