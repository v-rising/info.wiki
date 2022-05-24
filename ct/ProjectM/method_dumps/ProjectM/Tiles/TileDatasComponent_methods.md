Type: TileDatasComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	ProjectM.TilePivotSettings get_PivotSettings()
		this. = 0
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Int32 get_Version()
		ulong local1 = 0
		return local1



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Int32 get_ActiveVersion()
		return 4



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> tileDatas = this.TileDatas
		ulong local5 = 0
		System.Int32 32 = 32

		while (local5 < )
		    ulong local8 = 0

		    System.ThrowHelper.ThrowArgumentOutOfRangeException()
		    T[] _items = tileDatas._items
		     local10 = _items[]
		      = .

		    System.Boolean boolean = UnityEngine.Object.op_Equality()

		    if (boolean != False)

		        UnityEngine.GameObject gameObject = base.gameObject

		        System.String string = System.String.Format("TileModel ({0}) has painted TileDatas with a brush that is Null or Missing/Removed!", gameObject) //(String format, Object arg0)

		        UnityEngine.Debug.LogError(string) //(Object message)
		        System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> tileDatas2 = this.TileDatas

		        tileDatas2.RemoveAt(local5) //(Int32 index)
		    endif
            
		    System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> tileDatas3 = this.TileDatas
		    local5 += 1
		     += 8
		endwhile
        

		System.Boolean boolean2 = .AddSharedComponentData<ProjectM.Tiles.TileModelLayer>()

		if (this.CanMoveAfterSpawn != False)
            goto INSN_182C2D1A0
        endif

		System.Boolean boolean3 = .AddComponent<ProjectM.Tiles.StaticTileModel>(entity) //(Entity entity)

		INSN_182C2D1A0:

		this.GetAttachBufferRequirements()

		if ( == 0)
            goto INSN_182C2D1D5
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> dynamicBuffer = .AddBuffer<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()

		INSN_182C2D1D5:

		if ( == 0)
            goto INSN_182C2D1F5
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> dynamicBuffer2 = .AddBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()

		INSN_182C2D1F5:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		this.GetAttachBufferRequirements()

		if ( != 0)

		    syncedCollection.Include<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>(this) //(StunlockBehaviour componentSource)
		endif
        

		if ( == 0)
            goto INSN_182C2D7E3
        endif

		syncedCollection.Include<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(this) //(StunlockBehaviour componentSource)

		INSN_182C2D7E3:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Void GetAttachBufferRequirements(System.Boolean& needsParentBuffer, System.Boolean& needsChildrenBuffer)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		ProjectM.Tiles.PlacementTypeData allTaggedAttachmentFlags = ProjectM.Tiles.PlacementTypeData.GetAllTaggedAttachmentFlags()
		ProjectM.Tiles.PlacementTypeFloorFlags floorFlags = allTaggedAttachmentFlags.FloorFlags
		needsParentBuffer.m_value = local4
		needsChildrenBuffer.m_value = local4
		System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> tileDatas = this.TileDatas

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local3.

		    System.Boolean boolean2 = UnityEngine.Object.op_Equality()

		    if (boolean2 == False)
		          = local3.

		        ProjectM.Tiles.TileBrushPlacementComponent component = .GetComponent<ProjectM.Tiles.TileBrushPlacementComponent>()
		        ulong local18 = 0

		        System.Boolean boolean3 = UnityEngine.Object.op_Equality(component, local18) //(Object x, Object y)

		        if (boolean3 == False)
		            ProjectM.Tiles.PlacementTypeDataAsLongs types = component.Types
		            System.Int64 floorFlags2 = component.Types.FloorFlags

		            ProjectM.Tiles.PlacementTypeData placementTypeData = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags3 = placementTypeData.FloorFlags

		            System.Boolean boolean4 = .CheckAny()

		            if (boolean4 == False)
                        goto INSN_182C2D45D
                    endif

		            INSN_182C2D45D:
		            ProjectM.Tiles.PlacementTypeDataAsLongs attachesTo = component.AttachesTo
		            System.Int64 floorFlags4 = component.AttachesTo.FloorFlags

		            ProjectM.Tiles.PlacementTypeData placementTypeData2 = ProjectM.Tiles.PlacementTypeDataAsLongs.op_Implicit()
		            ProjectM.Tiles.PlacementTypeFloorFlags floorFlags5 = placementTypeData2.FloorFlags

		            System.Boolean boolean5 = .CheckAny()

		            if (boolean5 != False)
		            endif
                    

		            .Dispose()

		            if (local36 != 0)
                        goto INSN_182C2D53E
                    endif
		            return
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()
		            throw new System.NullReferenceException()

		            INSN_182C2D53E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Boolean TryCalculateTileBounds(ProjectM.Tiles.TileBrushType[] brushTypesPriorityOrder, ProjectM.BoundsMinMax& bounds)
		ulong local3 = 0
		System.Int32 length = brushTypesPriorityOrder.Length

		if (local3 < length)
		    ProjectM.Tiles.TileBrushType tileBrushType = brushTypesPriorityOrder[local3]

		    Unity.Mathematics.int2[] tilesForBrushType = this.GetTilesForBrushType(tileBrushType) //(TileBrushType brushType)

		    if (tilesForBrushType != 0)

		        if (tilesForBrushType.Length == 0)
		        endif
                
		        local3 += 1
		    endif
            

		    if (local3 == 0)
                goto INSN_182C2DB96
            endif

		    if ( == 0)
                goto INSN_182C2DB96
            endif
		    System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2> <>9__14_0 = ProjectM.Tiles.TileDatasComponent/<>c.<>9__14_0

		    if (<>9__14_0 != 0)
                goto INSN_182C2DB5B
            endif
		    ProjectM.Tiles.TileDatasComponent/<>c <>c = ProjectM.Tiles.TileDatasComponent/<>c.<>9
		    System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2> func = new System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2>()

		    func..ctor(<>c, {'<TryCalculateTileBounds>b__14_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		     += 8
		    ProjectM.Tiles.TileDatasComponent/<>c.<>9 = func

		    INSN_182C2DB5B:

		    ProjectM.BoundsMinMax boundsForTiles = ProjectM.Tiles.TileDatasComponent.GetBoundsForTiles<Unity.Mathematics.int2>()
		    System.Int64 local12 = 1
		    bounds.Min = constant33
		    return local12

		    INSN_182C2DB96:

		    [instruction error - managed method being called is null]
		    bounds.Min = constant39
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	ProjectM.BoundsMinMax CalculateTotalBounds()
		. = 18446744073709551614
		ulong local1 = 0

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local1.
		    System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2> <>9__15_0 = ProjectM.Tiles.TileDatasComponent/<>c.<>9__15_0

		    if (<>9__15_0 == 0)
		        ProjectM.Tiles.TileDatasComponent/<>c <>c = ProjectM.Tiles.TileDatasComponent/<>c.<>9
		        System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2> func = new System.Func`2<Unity.Mathematics.int2,Unity.Mathematics.int2>()

		        func..ctor(<>c, {'<CalculateTotalBounds>b__15_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		         += 16
		        ProjectM.Tiles.TileDatasComponent/<>c.<>9 = func
		    endif
            

		    ProjectM.BoundsMinMax boundsForTiles = ProjectM.Tiles.TileDatasComponent.GetBoundsForTiles<Unity.Mathematics.int2>()

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boundsForTiles == 0)

		        if ( == boundsForTiles)
		            ulong local14 = 0

		            ..ctor()
		        endif
                

		        T value = .Value

		        ProjectM.BoundsMinMax boundsMinMax = ProjectM.BoundsMinMax.Combine()
		        ulong local21 = 0

		        ..ctor()
		    endif
            

		    .Dispose()

		    if (local23 != 0)
                goto INSN_182C2CFA6
            endif

		    if ( == 0)
                goto INSN_182C2CF91
            endif

		    T value2 = .Value
		    return constant63

		    INSN_182C2CF91:

		    [instruction error - managed method being called is null]
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C2CFA6:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	static ProjectM.BoundsMinMax GetBoundsForTiles(System.Collections.Generic.IEnumerable`1<T> tiles, System.Func`2<T,Unity.Mathematics.int2> getTile)
		. = 18446744073709551614
		ulong local2 = 0
		ulong local3 = 0

		if (getTile != 0)

		    if (local2 != 0)
		          = local2.

		        if ( == 1)
		        endif
                

		        if (local2 == 0)
                    goto INSN_18231138C
                endif
		          = local2.

		        if ( == 1)
		        endif
                

		        if (local3 >= local10)
                    goto INSN_18231128B
                endif
		        local3 += local3

		        if (local3 == local10)
                    goto INSN_182311372
                endif
		        local3 += 1

		        INSN_18231128B:
		          = local3.
		          = local3.
		          = local3.
		        System.Int32 0x100000000 = 1
		        local12 += local3
		    endwhile
            
		    goto INSN_18231141F
            
		     += 0x100000000
		    local14 += 312
		    local14 += constant13

		    INSN_18231138C:

		    if (local2 == 0)
                goto INSN_1823113C6
            endif

		    INSN_1823113C6:

		    if (local16 != 0)
                goto INSN_182311425
            endif
		else

		    [instruction error - managed method being called is null]
		    tiles. = constant24
		endif
        
		return tiles
		throw new System.NullReferenceException()

		INSN_18231141F:
		throw new System.NullReferenceException()

		INSN_182311425:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	Unity.Mathematics.int2[] GetTilesForBrushType(ProjectM.Tiles.TileBrushType brushType)
		System.Int32 local3 = brushType.value__
		ulong local4 = 0
		ulong local5 = 0
		System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> tileDatas = this.TileDatas

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		      = local4.

		    System.Boolean isBrushOfCategory = ProjectM.Tiles.TileBrushHelpers.IsBrushOfCategory()

		    if (isBrushOfCategory != False)

		        if (local5 == 0)
		            System.Collections.Generic.List`1<Unity.Mathematics.int2> list = new System.Collections.Generic.List`1<Unity.Mathematics.int2>()

		            list..ctor()
		        endif
                
		          = local4.

		        local5.AddRange()
		    endif
            

		    .Dispose()

		    if (local13 != 0)
                goto INSN_182C2D9DF
            endif

		    if (local5 == 0)
                goto INSN_182C2D9BA
            endif

		    Unity.Mathematics.int2[] int2Array = local5.ToArray()
		    return int2Array

		    INSN_182C2D9BA:
		    ulong local15 = 0
		    return local15
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()
		    throw new System.NullReferenceException()

		    INSN_182C2D9DF:



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Boolean TryGetTileSnappingSettings(ProjectM.TilePivotSettings& pivotSettings, ProjectM.TileSnapType& snapType, System.Nullable`1<ProjectM.HeightPlacementConfig>& heightPlacementConfig)

		UnityEngine.GameObject gameObject = base.gameObject

		System.Boolean boolean = ProjectM.Tiles.TileModelComponent.TryGetStandardTileModelSnappingSettings(gameObject, pivotSettings, snapType, heightPlacementConfig) //(GameObject gameObject, TilePivotSettings& pivotSettings, TileSnapType& snapType, Nullable`1& heightPlacementConfig)
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	ProjectM.BoundsMinMax GetObjectSpaceTileBounds(ProjectM.BoundsMinMax localBounds)

		UnityEngine.Transform transform = localBounds.transform

		UnityEngine.Vector3 position = localBounds.position
		System.Single single = position.z

		[instruction error - managed method being called is null]
		  = single.

		UnityEngine.Transform transform2 = localBounds.transform

		UnityEngine.Quaternion rotation = localBounds.rotation

		[instruction error - managed method being called is null]
		  = localBounds.
		  = localBounds.
		  = localBounds.

		ProjectM.BoundsMinMax boundsMinMax = ProjectM.Tiles.TileUtility.TransformLocalBounds()
		this. = constant19
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	ProjectM.Tiles.TileRotation GetGlobalTileRotation()

		UnityEngine.Transform transform = base.transform

		UnityEngine.Vector3 eulerAngles = .eulerAngles
		System.Single single = eulerAngles.y

		ProjectM.Tiles.TileRotation tileRotationFromEulerY = ProjectM.Tiles.TileUtility.GetTileRotationFromEulerY(single) //(Single eulerY)
		return tileRotationFromEulerY
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileDatasComponent
	System.Void .ctor()
		this.CanMoveAfterSpawn = True
		System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData> list = new System.Collections.Generic.List`1<ProjectM.Tiles.TileBrushData>()

		list..ctor()
		this.TileDatas = list
		this.TileModelLayer = 2

		base..ctor()
		return


