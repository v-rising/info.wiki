Type: TileModelConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	System.Void OnUpdate()
		ProjectM.Tiles.TileModelConversionSystem/<>c__DisplayClass0_0 enumeratorInstance = new ProjectM.Tiles.TileModelConversionSystem/<>c__DisplayClass0_0()

		enumeratorInstance..ctor()
		enumeratorInstance.<>4__this = this

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileHeightsConversionSystem existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileHeightsConversionSystem>()
		enumeratorInstance.tileHeightConversion = existingSystem
		System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.TileData> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.TileData>()

		dictionary..ctor()
		enumeratorInstance.tileDataBlobCache = dictionary

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(enumeratorInstance, {'<OnUpdate>b__0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Tiles.TileModelComponent, ProjectM.PrefabGuidComponent>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	ProjectM.TileData GetOrCacheTileData(ProjectM.Tiles.TileModelComponent tileModelComponent, ProjectM.PrefabGUID prefabGuid, ProjectM.Tiles.TileHeightsConversionSystem tileHeightConversion, System.Collections.Generic.Dictionary`2<ProjectM.PrefabGUID,ProjectM.TileData> tileDataBlobCache)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0
		ulong local8 = 0

		System.Boolean boolean = .TryGetValue(local5, local6) //(TKey key, TValue& value)

		if (boolean == False)

		    ProjectM.Tiles.TileDatasComponent component = tileModelComponent.GetComponent<ProjectM.Tiles.TileDatasComponent>()
		    ulong local12 = 0

		    System.Boolean boolean2 = UnityEngine.Object.op_Inequality(component, local12) //(Object x, Object y)

		    if (boolean2 == False)

		        [instruction error - managed method being called is null]
		    else

		        ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData tileDataConversionData = component.ConvertTileDataComponent()
		        component. = constant22
		        ProjectM.Tiles.TileModelLayerEnum tileModelLayer = tileDataConversionData.TileModelLayer
		        component.m_CachedPtr = tileModelLayer
		        Unity.Collections.Allocator m_DeprecatedAllocator = tileDataConversionData.CollisionDatas.m_DeprecatedAllocator
		        component.TileDatas = m_DeprecatedAllocator
		        System.Int32 m_Length = tileDataConversionData.PlacementDatas.m_Length
		        component.CustomPivotPoint = m_Length
		        Unity.Collections.Allocator m_DeprecatedAllocator2 = tileDataConversionData.SurfaceFluffDatas.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator2
		        Unity.Collections.Allocator m_DeprecatedAllocator3 = tileDataConversionData.LineOfSightTileDatas.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator3
		        Unity.Collections.Allocator m_DeprecatedAllocator4 = tileDataConversionData.PathfindingTileDatas.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator4
		        Unity.Collections.Allocator m_DeprecatedAllocator5 = tileDataConversionData.GameplayHeights.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator5
		        Unity.Collections.Allocator m_DeprecatedAllocator6 = tileDataConversionData.TerrainHeights.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator6
		        Unity.Collections.Allocator m_DeprecatedAllocator7 = tileDataConversionData.CastleAreaTileDatas.m_DeprecatedAllocator
		        component. = m_DeprecatedAllocator7
		        Unity.Mathematics.int2 int2 = tileDataConversionData.PlacementLocalBounds.Max
		        component. = int2
		    endif
            

		    UnityEngine.GameObject gameObject = tileModelComponent.gameObject

		    System.Boolean boolean3 = ProjectM.PrefabPlacementUtility.TryGetSettingsFor()

		    ProjectM.Tiles.RestrictPlacementAreaAuthoring component2 = tileModelComponent.GetComponent<ProjectM.Tiles.RestrictPlacementAreaAuthoring>()
		    ulong local32 = 0

		    System.Boolean boolean4 = UnityEngine.Object.op_Equality(component2, local32) //(Object x, Object y)

		    if (boolean4 != False)
                goto INSN_182C338E5
            endif
		    ulong local35 = 0
		    component += 1

		    ..ctor()

		    INSN_182C338E5:

		    [instruction error - managed method being called is null]
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.
		      = local8.

		    ProjectM.TileData tileData = ProjectM.Tiles.TileModelConversionSystem.CreateTileBlobData()

		    .Dispose()
		    throw new System.NullReferenceException()
		    return tileData
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static ProjectM.TileData CreateTileBlobData(ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData tileData, ProjectM.TilePivotSettings pivotSettings, ProjectM.TileSnapType snapType, System.Nullable`1<ProjectM.HeightPlacementConfig> heightPlacementConfig, ProjectM.BoundsMinMax restrictionAreaBounds, Unity.Collections.Allocator tempAllocator)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		Unity.Collections.Allocator m_DeprecatedAllocator = tileData.CastleAreaTileDatas.m_DeprecatedAllocator

		System.Boolean isEmpty = .IsEmpty()

		if (isEmpty == False)
		endif
        

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()

		..ctor()

		ProjectM.TileBlob tileBlob = .ConstructRoot<ProjectM.TileBlob>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.CollisionData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray2d<ProjectM.PlacementData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.SurfaceFluffData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.PathfindingTileData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.LineOfSightTileData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.TileHeightData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.TileHeightData>()

		ProjectM.Tiles.TileModelConversionSystem.BlobifyTileDataArray<ProjectM.CastleAreaTileData>()
		tileBlob.TileTypes = local6
		tileBlob.LocalBounds = local23
		Unity.Collections.Allocator m_DeprecatedAllocator2 = tileData.CastleAreaTileDatas.m_DeprecatedAllocator
		tileBlob.Layer = 0
		System.Single single = pivotSettings.CustomPivotPoint.y
		tileBlob.PivotSettings.CustomPivotPoint.y = single
		tileBlob.TileGridSnapType = snapType
		tileBlob.HeightPlacementConfig = constant105
		  = heightPlacementConfig.
		tileBlob. = m_DeprecatedAllocator2
		  = heightPlacementConfig.
		tileBlob. = single

		Unity.Entities.BlobAssetReference`1<ProjectM.TileBlob> blobAssetReference = .CreateBlobAssetReference<ProjectM.TileBlob>(4) //(Allocator allocator)

		.Dispose()

		if (constant109 != 0)
            goto INSN_182C33580
        endif
		return blobAssetReference

		INSN_182C33580:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void BlobifyTileDataArray(Unity.Entities.BlobBuilder blobBuilder, Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<TileDataType>> tileDatas, ProjectM.TileType tileType, ProjectM.Tiles.TileDatas`1<TileDataType>& blobDataFieldRef, ProjectM.TileType& allIncludedTileTypes)
		ulong local5 = 0

		System.Boolean local6 = tileDatas.IsCreated

		if (local6 != False)
		      = local6.

		    System.Int32 local7 = tileDatas.Length

		    if (local7 != 0)

		        System.Int32 local8 = tileDatas.Length



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void BlobifyTileDataArray2d(Unity.Entities.BlobBuilder blobBuilder, Unity.Collections.NativeArray`1<ProjectM.Tiles.TileDatas2dArray`1/TempDataStruct<TileDataType>> tileDatas, ProjectM.BoundsMinMax localBounds, ProjectM.TileType tileType, ProjectM.Tiles.TileDatas2dArray`1<TileDataType>& blobDataFieldRef, ProjectM.TileType& allIncludedTileTypes)
		ulong local6 = 0

		System.Int32 totalTiles = localBounds.GetTotalTiles()
		System.Boolean local9 = totalTiles != 
		  = totalTiles.

		System.Boolean isCreated = tileDatas.IsCreated
		ulong local11 = 0

		if (isCreated == False)
		    System.Int32 1 = 1
		else
		    System.Boolean local12 =  == local11
		endif
        
		isCreated = local9

		if ( != local11)
            goto INSN_182313103
        endif

		Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray = .Allocate<System.Boolean>()

		Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray2 = .Allocate<System.Boolean>()

		if ( <= local11)
            goto INSN_18231316D
        endif
		  = blobBuilderArray2.

		T item = .Item
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		item. = constant17
		item. = 
		item. = constant17
		item. = 
		item. = constant17
		item. = 
		item. = constant17
		item. = 
		item. = constant17
		item. = 

		System.Boolean item2 = .Item
		 += local11
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		//UNKNOWN CLASS OFFSET READ HERE
		local11 += 1
		local11 += 168
		item2.m_value = 0

		INSN_182313103:

		Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray3 = .Allocate<System.Boolean>()
		System.Int32 8 = 8

		Unity.Entities.BlobBuilderArray`1<System.Boolean> blobBuilderArray4 = .Allocate<System.Boolean>()

		if (local9 == False)
            goto INSN_18231316D
        endif

		UnityEngine.Debug.LogError("Missmatch between tile count and bound size") //(Object message)

		INSN_18231316D:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	ProjectM.Tiles.TileModelConversionSystem/TileDataConversionData ConvertTileDataComponent(ProjectM.PrefabGUID prefabGuid, ProjectM.Tiles.TileDatasComponent tileDatasComponent, ProjectM.Tiles.TileHeightsConversionSystem tileHeightConversion)
		. = 18446744073709551614
		ulong local6 = 0
		ulong local7 = 0
		ulong local10 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local11 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local12 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local13 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local14 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local15 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local16 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		System.Collections.Generic.Dictionary`2<ProjectM.Tiles.ITileBrushComponent,System.Collections.Generic.List`1<Unity.Mathematics.int2>> dictionary = new System.Collections.Generic.Dictionary`2<ProjectM.Tiles.ITileBrushComponent,System.Collections.Generic.List`1<Unity.Mathematics.int2>>()

		dictionary..ctor()

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local6.

		    System.Type typeFromHandle = System.Type.GetTypeFromHandle({'ITileBrushComponent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		    UnityEngine.Component[] components = .GetComponents(typeFromHandle) //(Type type)

		    if ( != 0)

		        if (local7 < components.Length)
		            UnityEngine.Component component = components[local7]

		            System.Boolean boolean2 = dictionary.TryGetValue()

		            if (boolean2 != False)
                        goto INSN_182C31A69
                    endif
		            System.Collections.Generic.List`1<Unity.Mathematics.int2> list = new System.Collections.Generic.List`1<Unity.Mathematics.int2>()

		            list..ctor()
		            throw new System.NullReferenceException()

		            INSN_182C31A69:
		              = local6.

		            list.AddRange(components) //(IEnumerable`1 collection)
		            local7 += 1
		        endwhile
                
		        goto INSN_182C32A98
                
		        local7 += 1
		        ulong local30 = 0

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32AA8
                endif

		        if (local7 == 0)
                    goto INSN_182C31B07
                endif
		        System.Int32 -1 = 4294967295

		        INSN_182C31B07:
		        ulong local32 = 0

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator2 = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current = enumerator2.current

		        System.Boolean boolean3 = .MoveNext()

		        if (boolean3 == False)
                    goto INSN_182C31C27
                endif

		        if (local30 >= local37)
                    goto INSN_182C31BD7
                endif
		        local30 += local30
		        local30 += 1

		        INSN_182C31BD7:
		          = local30.

		        ProjectM.Tiles.TileModelConversionSystem.TryExpandBounds<ProjectM.PlacementData>(local32, local6, local30) //(BoundsMinMax& bounds, List`1 tiles, ITileData data)
		        local6 += local6
		        local30 += 328
		        local30 += constant135

		        INSN_182C31C27:
		        local31 += 1
		        ulong local40 = 0

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32AB9
                endif

		        if (local31 == 0)
                    goto INSN_182C31CA0
                endif
		        System.Int32 local41 = local31 - 1

		        INSN_182C31CA0:

		        ..ctor()

		        System.Collections.Generic.Dictionary`2/Enumerator<TKey,TValue> enumerator3 = .GetEnumerator()
		        System.Collections.Generic.KeyValuePair`2<TKey,TValue> current2 = enumerator3.current

		        System.Boolean boolean4 = .MoveNext()

		        if (boolean4 == False)
                    goto INSN_182C31ED2
                endif

		        if (local40 >= local47)
                    goto INSN_182C31D8B
                endif
		        local40 += local40
		        local40 += 1

		        INSN_182C31D8B:
		          = local40.

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.AiLineOfSightTileData>(local6, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.CollisionData>(local10, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.PlacementData>(local11, local32, local6, local40) //(NativeArray`1& result, BoundsMinMax bounds, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.SurfaceFluffData>(local11, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.LineOfSightTileData>(local12, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.PathfindingTileData>(local13, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)

		        ProjectM.Tiles.TileModelConversionSystem.TryAddData<ProjectM.CastleAreaTileData>(local16, local6, local40) //(NativeList`1 result, List`1 tiles, ITileData data)
		        local6 += local6
		         += 328
		         += constant155

		        INSN_182C31ED2:
		        local41 += 1
		        ulong local51 = 0

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32ACA
                endif

		        if (local41 == 0)
                    goto INSN_182C31F43
                endif
		        System.Int32 local52 = local41 - 1
		        local41 = local52
		        if ( == 563) local41 = local52

		        INSN_182C31F43:
		        ulong local53 = 0

		        System.Boolean boolean5 = .TryGetValue()

		        if (boolean5 == False)
                    goto INSN_182C32058
                endif

		        if (local51 >= )
                    goto INSN_182C32058
                endif
		        ulong local55 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local51.
		        System.Int32 0 = 0

		        .Add(local53) //(T& value)
		        local51 += 1

		        INSN_182C32058:

		        System.Boolean boolean6 = .TryGetValue()

		        if (boolean6 == False)
                    goto INSN_182C320E8
                endif

		        if (local51 >= )
                    goto INSN_182C320E8
                endif
		        ulong local57 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local51.
		        System.Int32 0 = 0

		        .Add(local53) //(T& value)
		        local51 += 1

		        INSN_182C320E8:

		        System.Int32 length = .Length

		        if (length != 0)
                    goto INSN_182C32251
                endif

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator4 = .GetEnumerator()

		        System.Boolean boolean7 = .MoveNext()

		        if (boolean7 == False)
                    goto INSN_182C321E0
                endif

		        T current3 = .Current
		          = .
		        ulong local65 = 0
		         += constant218
		         += 1

		        .Add(local53) //(T& value)

		        INSN_182C321E0:
		        local41 += 1

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32ADE
                endif

		        if (local41 == 0)
                    goto INSN_182C32251
                endif
		        System.Int32 local69 = local41 - 1
		        local41 = local69
		        if ( == 737) local41 = local69

		        INSN_182C32251:

		        System.Int32 length2 = .Length

		        if (length2 != 0)
                    goto INSN_182C323BD
                endif

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator5 = .GetEnumerator()

		        System.Boolean boolean8 = .MoveNext()

		        if (boolean8 == False)
                    goto INSN_182C3234C
                endif

		        T current4 = .Current
		          = .
		        ulong local77 = 0

		        .Add(local53) //(T& value)

		        INSN_182C3234C:
		        local41 += 1
		        ulong local80 = 0

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32AE8
                endif

		        if (local41 == 0)
                    goto INSN_182C323BD
                endif
		        System.Int32 local81 = local41 - 1
		        local41 = local81
		        if ( == 883) local41 = local81

		        INSN_182C323BD:

		        Unity.Collections.NativeArray`1/Enumerator<T> enumerator6 = .GetEnumerator()
		        System.Int64 local84 = 4

		        System.Boolean boolean9 = .MoveNext()

		        if (boolean9 == False)
                    goto INSN_182C32585
                endif

		        T current5 = .Current
		          = .

		        System.Int32 length3 = .Length

		        if (local80 >= length3)
                    goto INSN_182C3254B
                endif

		        T item = .Item
		          = .
		        System.Boolean local92 =  == local53
		        System.Boolean local93 = local51 == local53

		        if ( != local53)
                    goto INSN_182C32544
                endif

		        if (local80 == 0)
                    goto INSN_182C32544
                endif

		        .set_Item(local80, local12) //(Int32 index, T value)

		        INSN_182C32544:
		        local80 += 1

		        INSN_182C3254B:
		        ulong local94 = 0

		        .Add(local53) //(T& value)

		        INSN_182C32585:
		        local41 += 1
		        ulong local96 = 0

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32AF2
                endif

		        if (local41 == 0)
                    goto INSN_182C325E2
                endif
		        System.Int32 local97 = local41 - 1
		        local41 = local97
		        if ( == 0x46E) local41 = local97

		        INSN_182C325E2:

		        ProjectM.Gameplay.DestroyOnMountedCollisionComponent component2 = .GetComponent<ProjectM.Gameplay.DestroyOnMountedCollisionComponent>()
		        ulong local100 = 0

		        System.Boolean boolean10 = UnityEngine.Object.op_Inequality(component2, local100) //(Object x, Object y)

		        System.Int32 length4 = .Length

		        if (local96 >= length4)
                    goto INSN_182C326D5
                endif

		        T item2 = .Item
		          = .

		        if (boolean10 != False)
                    goto INSN_182C32697
                endif

		        if (constant288 == 1)
                    goto INSN_182C32697
                endif

		        INSN_182C32697:

		        INSN_182C326D5:

		        [instruction error - managed method being called is null]

		        ProjectM.BoundsMinMax boundsForTiles = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.CollisionData>(local15) //(NativeList`1 tiles)

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsMinMax2 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles2 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.SurfaceFluffData>()

		        ProjectM.BoundsMinMax boundsMinMax3 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles3 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.LineOfSightTileData>()

		        ProjectM.BoundsMinMax boundsMinMax4 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles4 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.PathfindingTileData>()

		        ProjectM.BoundsMinMax boundsMinMax5 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles5 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.TileHeightData>()

		        ProjectM.BoundsMinMax boundsMinMax6 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles6 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.TileHeightData>()

		        ProjectM.BoundsMinMax boundsMinMax7 = ProjectM.BoundsMinMax.Combine()

		        ProjectM.BoundsMinMax boundsForTiles7 = ProjectM.Tiles.TileModelConversionSystem.GetBoundsForTiles<ProjectM.CastleAreaTileData>()

		        ProjectM.BoundsMinMax boundsMinMax8 = ProjectM.BoundsMinMax.Combine()

		        .Dispose()

		        if (local7 != 0)
                    goto INSN_182C32B1B
                endif
		        return constant358
		        throw new System.NullReferenceException()
		        throw new System.IndexOutOfRangeException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182C32A98:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182C32AA8:
		        throw new System.NullReferenceException()

		        INSN_182C32AB9:
		        throw new System.NullReferenceException()

		        INSN_182C32ACA:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182C32ADE:

		        INSN_182C32AE8:

		        INSN_182C32AF2:
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()
		        throw new System.NullReferenceException()

		        INSN_182C32B1B:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static ProjectM.BoundsMinMax GetBoundsForTiles(Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<T>> tiles)
		ulong local2 = 0
		ulong local3 = 0

		[instruction error - managed method being called is null]

		if (local2 != 0)
		      = local2.

		    Unity.Collections.NativeArray`1/Enumerator<T> enumerator = .GetEnumerator()
		      = enumerator.

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		          = boolean.

		        T current = .Current
		         += 1
		        local14 += constant13
		    endif
            
		    ulong local19 = 0
		      = local3.

		    if (local19 >= il2cppMethodInfo)
                goto INSN_182313BD6
            endif
		    local19 += local19

		    if ( == IDisposable)
                goto INSN_182313BFC
            endif
		    local19 += 1

		    INSN_182313BD6:
		      = local19.

		    if (local18 != 0)
                goto INSN_182313C4D
            endif

		    INSN_182313BFC:
		     += constant20
		    local19 += 312
		    local19 += constant14
		else

		    [instruction error - managed method being called is null]
		endif
        
		tiles.m_ListData = constant23
		return tiles

		INSN_182313C4D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void TryAddData(Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<T>> result, System.Collections.Generic.List`1<Unity.Mathematics.int2> tiles, ProjectM.Tiles.ITileData data)
		. = 18446744073709551614
		ulong local3 = 0

		if (local3 != 0)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        local8 = data
		          = local8.

		        System.Collections.Generic.List`1/Enumerator<ProjectM.Tiles.TileDatas`1/DataStruct<T>> enumerator2 = result.GetEnumerator(local3) //()
		    endif
            
		    ulong local11 = 0

		    if (local11 >= MoveNext)
                goto INSN_182314C86
            endif
		    local11 += local11
		    local11 += 1

		    INSN_182314C86:
		      = local11.

		    if (local10 != 0)
                goto INSN_182314CEB
            endif
		     += constant31
		    local11 += 312
		    local11 += Enumerator
		endif
        
		return
		throw new System.NullReferenceException()

		INSN_182314CEB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void TryAddData(Unity.Collections.NativeArray`1<ProjectM.Tiles.TileDatas2dArray`1/TempDataStruct<T>>& result, ProjectM.BoundsMinMax bounds, System.Collections.Generic.List`1<Unity.Mathematics.int2> tiles, ProjectM.Tiles.ITileData data)
		. = 18446744073709551614
		ulong local4 = 0
		ulong local7 = 0

		if (local4 != 0)
		      = local4.

		    System.Boolean isCreated = result.IsCreated

		    if (isCreated == False)
		        ulong local9 = 0

		        System.Int32 totalTiles = bounds.GetTotalTiles()
		        ulong local11 = 0
		          = local11.

		        ..ctor()
		        result.m_Buffer = local11
		    endif
            

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean == False)
                goto INSN_182315B19
            endif

		    System.Boolean boolean2 = bounds.Contains(local4) //(int2 tile)

		    if (boolean2 == False)
                goto INSN_182315A7F
            endif

		    System.Int32 localIndexFromWorldTile = bounds.GetLocalIndexFromWorldTile(local4) //(int2 worldTile)

		    if (localIndexFromWorldTile >= )
                goto INSN_182315943
            endif
		    local20 = data
		    local21 = data
		    local22 = data
		    local23 = data
		    local24 = data
		    local25 = data
		    local26 = data
		    local27 = data
		    local28 = data
		    local29 = data
		    System.Int64 local31 = localIndexFromWorldTile * 168
		    local31.m_value = local28
		    local31. = local29
		    local31. = local28
		    local31. = local29
		    local31. = local28
		    local31. = local29
		    local31. = local28
		    local31. = local29
		    local31. = local28
		    local31. = local29
		    local31. = 0

		    INSN_182315943:
		    System.Int64 local32 = 4
		    System.Object[] local33 = new System.Object[4]
		    local33[0] = local33
		      = result.
		    local33[1] = local33
		    local33[2] = local33
		    local33[3] = local33

		    System.String string = System.String.Format("localIndex out of bounds - localIndex: {0}, result.Length: {1}, tile: {2}, bounds: {3}", local33) //(String format, Object[] args)

		    INSN_182315A7F:
		      = result.

		    System.String string2 = System.String.Format("tile out of bounds - result.Length: {0}, tile: {1}, bounds: {2}", string, string, string) //(String format, Object arg0, Object arg1, Object arg2)
		    ulong local40 = 0

		    UnityEngine.Debug.LogError(string2) //(Object message)

		    INSN_182315B19:
		    ulong local42 = 0

		    if (local42 >= local40)
                goto INSN_182315B76
            endif
		    local42 += local42

		    if (constant78 == IDisposable)
                goto INSN_182315BA0
            endif
		    local42 += 1

		    INSN_182315B76:
		      = local42.

		    if (local41 != 0)
                goto INSN_182315C23
            endif

		    INSN_182315BA0:
		     += constant80
		    local42 += 312
		    local42 += Enumerator
		endif
        
		return
		throw new System.NullReferenceException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.IndexOutOfRangeException()
		throw new System.NullReferenceException()

		INSN_182315C23:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void TryExpandBounds(ProjectM.BoundsMinMax& bounds, System.Collections.Generic.List`1<Unity.Mathematics.int2> tiles, ProjectM.Tiles.ITileData data)
		ulong local4 = 0

		if (local4 != 0)

		    System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		    System.Boolean boolean = .MoveNext()

		    if (boolean != False)
		        local4 += 1
		        local4 += local9

		        [instruction error - managed method being called is null]

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()
		        bounds.Min = constant24
		    endif
            
		    ulong local16 = 0

		    if (local16 >= MoveNext)
                goto INSN_182316086
            endif
		    local16 += local16
		    local16 += 1

		    INSN_182316086:
		      = local16.

		    if (local15 != 0)
                goto INSN_1823160DB
            endif
		     += constant29
		    local16 += 312
		    local16 += Enumerator
		endif
        
		return

		INSN_1823160DB:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	System.Void TryAddHeights(ProjectM.PrefabGUID prefabGuid, Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>> gameplayHeightTiles, Unity.Collections.NativeList`1<ProjectM.Tiles.TileDatas`1/DataStruct<ProjectM.TileHeightData>> terrainHeightTiles, ProjectM.Tiles.TileHeightsConversionSystem tileHeightConversion)
		System.Int32 local5 = prefabGuid.GuidHash
		ulong local6 = 0
		ulong local7 = 0

		System.Boolean boolean = .TryGetValue(local5, local6) //(TKey key, TValue& value)

		if (boolean != False)
		      = local6.

		    if (local6 < local6)
		        ulong local9 = 0

		        System.ThrowHelper.ThrowArgumentOutOfRangeException()
		          = local6.

		        gameplayHeightTiles.Add(local7) //(T& value)
		        local6 += 1
		        local6 += 12

		        if (local6 == 0)
		        else

		            System.Boolean boolean2 = .TryGetValue(local5, local6) //(TKey key, TValue& value)

		            if (boolean2 != False)
		                  = local6.

		                if (local6 < Add)
		                    ulong local11 = 0

		                    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		                      = local6.

		                    terrainHeightTiles.Add(local7) //(T& value)
		                    local6 += 1
		                    local6 += 12
		                endif
                        
		                return
		            endif
                    
		            throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void AddTileDataEntityComponents(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.TileData tileData)

		System.Boolean boolean = .AddComponentData<ProjectM.TileData>()

		System.Boolean boolean2 = .AddComponent<ProjectM.TileBounds>(entity) //(Entity entity)
		ulong local5 = 0

		System.Boolean boolean3 = .AddSharedComponentData<ProjectM.TileModelRegistrationState>(entity, local5) //(Entity entity, T componentData)

		ProjectM.TileBlob value = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileCollisionTag>()

		ProjectM.TileBlob value2 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TilePlacementTag>()

		ProjectM.TileBlob value3 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileSurfaceFluffTag>()

		ProjectM.TileBlob value4 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileLineOfSightTag>()

		ProjectM.TileBlob value5 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TilePathfindingTag>()

		ProjectM.TileBlob value6 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileHeightTag>()

		ProjectM.TileBlob value7 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileRestrictionAreaTag>()

		ProjectM.TileBlob value8 = .Value

		ProjectM.Tiles.TileModelConversionSystem.AddTagComponentIfExists<ProjectM.TileCastleAreaTag>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static System.Void AddTagComponentIfExists(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity, ProjectM.TileType allTileTypes, ProjectM.TileType expectedTileType)

		if (expectedTileType != allTileTypes)

		    System.Boolean boolean = .AddComponent(entity) //(Entity entity)
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	static ProjectM.BoundsMinMax GetRestrictionAreaBounds(ProjectM.Tiles.TileModelComponent tileModelComponent)

		ProjectM.Tiles.RestrictPlacementAreaAuthoring component = il2cppMethodInfo.GetComponent<ProjectM.Tiles.RestrictPlacementAreaAuthoring>()
		ulong local3 = 0

		System.Boolean boolean = UnityEngine.Object.op_Equality(component, local3) //(Object x, Object y)

		if (boolean == False)
		    ulong local6 = 0
		     += 1

		    ..ctor()
		    tileModelComponent. = local6
		    return tileModelComponent
		endif
        

		[instruction error - managed method being called is null]
		tileModelComponent. = constant26
		return tileModelComponent
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


