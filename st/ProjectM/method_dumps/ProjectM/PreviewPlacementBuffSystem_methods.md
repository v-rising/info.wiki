Type: PreviewPlacementBuffSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.PreviewPlacementBuff>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant63

		Unity.Entities.World world = base.World

		ProjectM.CollisionSystem existingSystem = world.GetExistingSystem<ProjectM.CollisionSystem>()
		this._CollisionSystem = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.PrefabCollectionSystem existingSystem2 = world2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem2

		Unity.Entities.World world3 = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem3 = world3.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem3
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[45]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Translation>()
		local13[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Rotation>()
		local13[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Scale>()
		local13[2] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.NonUniformScale>()
		local13[3] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToWorld>()
		local13[4] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.Parent>()
		local13[5] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadWrite<Unity.Transforms.LocalToParent>()
		local13[6] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderBounds>()
		local13[7] = componentType9

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.WorldRenderBounds>()
		local13[8] = componentType10

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.PerInstanceCullingTag>()
		local13[9] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.RenderMesh>()
		local13[10] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PreviewBuildingPlacement>()
		local13[11] = componentType13

		Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PrefabGUID>()
		local13[12] = componentType14

		Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AttachedBuffer>()
		local13[13] = componentType15

		Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadWrite<Unity.Entities.LinkedEntityGroup>()
		local13[14] = componentType16

		Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Tiles.NetworkedPrefabChildren>()
		local13[15] = componentType17

		Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TilePosition>()
		local13[16] = componentType18

		Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileBounds>()
		local13[17] = componentType19

		Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileData>()
		local13[18] = componentType20

		Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TilePlacementTag>()
		local13[19] = componentType21

		Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.ReadWrite<ProjectM.IsPreviewingPlacement>()
		local13[20] = componentType22

		Unity.Entities.ComponentType componentType23 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileModelRegistrationState>()
		local13[21] = componentType23

		Unity.Entities.ComponentType componentType24 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		local13[22] = componentType24

		Unity.Entities.ComponentType componentType25 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		local13[23] = componentType25

		Unity.Entities.ComponentType componentType26 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CastleBuilding.CastleBuildingHideInPreview>()
		local13[24] = componentType26

		Unity.Entities.ComponentType componentType27 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StaticHierarchyBuffer>()
		local13[25] = componentType27

		Unity.Entities.ComponentType componentType28 = Unity.Entities.ComponentType.ReadWrite<ProjectM.StaticHierarchyData>()
		local13[26] = componentType28

		Unity.Entities.ComponentType componentType29 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.UseHybridModel>()
		local13[27] = componentType29

		Unity.Entities.ComponentType componentType30 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Hybrid.HybridModelSeed>()
		local13[28] = componentType30

		Unity.Entities.ComponentType componentType31 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_FourSplits>()
		local13[29] = componentType31

		Unity.Entities.ComponentType componentType32 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_TwoSplits>()
		local13[30] = componentType32

		Unity.Entities.ComponentType componentType33 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Wallpaper_NotSplit>()
		local13[31] = componentType33

		Unity.Entities.ComponentType componentType34 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperStyles>()
		local13[32] = componentType34

		Unity.Entities.ComponentType componentType35 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperInstanceBuffer>()
		local13[33] = componentType35

		Unity.Entities.ComponentType componentType36 = Unity.Entities.ComponentType.ReadWrite<ProjectM.WallpaperForceDamaged>()
		local13[34] = componentType36

		Unity.Entities.ComponentType componentType37 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.WorldToLocal_Tag>()
		local13[35] = componentType37

		Unity.Entities.ComponentType componentType38 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousM>()
		local13[36] = componentType38

		Unity.Entities.ComponentType componentType39 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.BuiltinMaterialPropertyUnity_MatrixPreviousMI_Tag>()
		local13[37] = componentType39

		Unity.Entities.ComponentType componentType40 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.BuiltinMaterialPropertyUnity_MotionVectorsParams>()
		local13[38] = componentType40

		Unity.Entities.ComponentType componentType41 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.BuiltinMaterialPropertyUnity_RenderingLayer>()
		local13[39] = componentType41

		Unity.Entities.ComponentType componentType42 = Unity.Entities.ComponentType.ReadWrite<Unity.Rendering.BuiltinMaterialPropertyUnity_WorldTransformParams>()
		local13[40] = componentType42

		Unity.Entities.ComponentType componentType43 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.ShaderProperty_DitherAlpha>()
		local13[41] = componentType43

		Unity.Entities.ComponentType componentType44 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.ShaderProperty_BlinkColor>()
		local13[42] = componentType44

		Unity.Entities.ComponentType componentType45 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.ShaderProperty_DissolveColor>()
		local13[43] = componentType45

		Unity.Entities.ComponentType componentType46 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Presentation.ShaderProperty_DissolveHeightMultiplier>()
		local13[44] = componentType46
		System.Collections.Generic.HashSet`1<Unity.Entities.ComponentType> hashSet = new System.Collections.Generic.HashSet`1<Unity.Entities.ComponentType>()

		hashSet..ctor(local13) //(IEnumerable`1 collection)
		this._ValidComponents = hashSet

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		ulong local63 = 0
		this._ServerDebugSettings = constant172
		System.Int32 4 = 4

		..ctor(4) //(Allocator allocator)
		this._RequiredPrefabs = local63
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local3 = 0
		System.Int32 112 = 112
		ulong local5 = 0
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = _PrefabCollectionSystem._PrefabGuidToEntityMap
		ProjectM.CollisionSystem _CollisionSystem = this._CollisionSystem

		Unity.Physics.CollisionWorld collisionWorldAndComplete = _CollisionSystem.GetCollisionWorldAndComplete()
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		  = collisionWorldAndComplete.
		SingletonAccessor`1<ProjectM.SyncedServerDebugSettings> _ServerDebugSettings = this._ServerDebugSettings

		ProjectM.SyncedServerDebugSettings smart = ProjectM.SyncedServerDebugSettings.GetSmart()

		if (smart != 0)
		    System.Int64 local17 = 306

		    [instruction error - managed method being called is null]

		    if (smart != 0)
		        System.Int64 local19 = 304

		        [instruction error - managed method being called is null]

		        if (smart != 0)
		            ulong local20 = 0

		            UnityEngine.Vector2 mouseScrollDelta = UnityEngine.Input.mouseScrollDelta
		            ulong local22 = 0

		            if (constant20 <= local22)
		                ulong local23 = 0

		                UnityEngine.Vector2 mouseScrollDelta2 = UnityEngine.Input.mouseScrollDelta

		                if (local22 <= )
                            goto INSN_18481C907
                        endif
		            else
		                System.Single _DebugOffsetY = this._DebugOffsetY
		            endif
                    
		            this._DebugOffsetY = _DebugOffsetY
		        endif
                

		        base.CompleteDependency()
		        System.Int32 3 = 3

		        Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		        Unity.Collections.NativeArray`1<ProjectM.PreviewPlacementBuff> nativeArray2 = .ToComponentDataArray<ProjectM.PreviewPlacementBuff>()

		        if (local5 < )
		            System.Int64 local34 = local5 * 112
		            ulong local43 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (local33 != 0)
		                ulong local45 = 0
		            endif
                    
		            ulong local46 = 0

		            [instruction error - managed method being called is null]

		            [instruction error - managed method being called is null]

		            if (local33 == 0)
                        goto INSN_18481CA5C
                    endif

		            System.Boolean boolean = this.CreatePreview()

		            if (boolean == False)
                        goto INSN_18481CA74
                    endif

		            INSN_18481CA5C:

		            this.UpdatePreviewPosition()

		            INSN_18481CA74:
		            local5 += 1
		        endwhile
                
		        goto INSN_18481CA8C
                
		    else
		        local5 += 1
		    endif
            
		    throw new System.MissingMethodException()

		    if (local5 != 0)
                goto INSN_18481CB1C
            endif

		    if (local5 == 0)
                goto INSN_18481CAD9
            endif
		    System.Int32 -1 = 4294967295

		    if ( != 342)
                goto INSN_18481CAD9
            endif

		    INSN_18481CAD9:
		    throw new System.MissingMethodException()

		    if (constant46 != 0)
                goto INSN_18481CB27
            endif
		    return

		    INSN_18481CB1C:

		    INSN_18481CB27:



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void ConvertPreviewOnDemand()



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Boolean CreatePreview(Unity.Entities.Entity buffEntity, ProjectM.PreviewPlacementBuff& buff, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap)
		ulong local5 = 0

		System.Boolean boolean = prefabLookupMap.TryGetValue()
		ulong local8 = 0

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.SpawnChainData/SpawnChainBlueprint>(local8) //(Entity entity)

		    if (boolean2 == False)
		    else
		        ulong local12 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.SpawnChainData/SpawnChainBlueprint componentData = .GetComponentData<ProjectM.SpawnChainData/SpawnChainBlueprint>(local12) //(Entity entity)
		        ProjectM.PrefabGUID local15 = componentData.BuildingPreviewPrefab
		        ProjectM.PrefabGUID local16 = componentData.BuildingPreviewPrefab

		        System.Boolean boolean3 = prefabLookupMap.TryGetValue()

		        if (boolean3 == False)
                    goto INSN_18481AC59
                endif
		    endif
            
		    ulong local18 = 0
		    buff.PreviewPrefabGuid = local16

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    ulong local20 = 0

		    Unity.Entities.Entity entity = .Instantiate(local18) //(Entity srcEntity)
		    buff.PreviewEntity = entity

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    .SetComponentData<ProjectM.PreviewPlacementBuff>(buffEntity, local20) //(Entity entity, T componentData)

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager
		    Unity.Entities.Entity previewEntity = buff.PreviewEntity
		    ulong local33 = 0

		    System.Boolean boolean4 = .AddComponentData<ProjectM.PreviewBuildingPlacement>(previewEntity, local33) //(Entity entity, T componentData)
		    Unity.Entities.Entity editingEntity = buff.EditingEntity
		    ulong local36 = 0

		    [instruction error - managed method being called is null]
		    ulong local37 = 0

		    [instruction error - managed method being called is null]

		    if (boolean4 == False)
                goto INSN_18481AC28
            endif

		    editingEntity..ctor(8, local37) //(Int32 capacity, Allocator allocator)

		    this.CreatePreviewForAttachedChildren()

		    this.Dispose()

		    INSN_18481AC28:
		    Unity.Entities.Entity previewEntity2 = buff.PreviewEntity

		    this.InstantiateNetworkedChildrenAndStripPreview(previewEntity2) //(Entity previewEntity)
		    return True

		    INSN_18481AC59:

		    System.String string = this.ToString()

		    System.String string2 = System.String.Concat("SpawnChain Prefab with guid ", string, " does not exist!") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogError(string2) //(Object message)
		endif
        

		System.String string3 = prefabLookupMap.ToString()

		System.String string4 = System.String.Concat("Prefab with guid ", string3, " does not exist!") //(String str0, String str1, String str2)

		UnityEngine.Debug.LogError(string4) //(Object message)



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void CreatePreviewForAttachedChildren(Unity.Entities.Entity existingEntity, Unity.Entities.Entity previewEntity, Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabLookupMap, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> checkedEntities)
		ulong local5 = 0

		System.Boolean boolean = .Contains(existingEntity) //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = .Add(existingEntity) //(T item)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Transforms.Translation componentData = this.GetComponentData<Unity.Transforms.Translation>()
		      = componentData.

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Transforms.Rotation componentData2 = this.GetComponentData<Unity.Transforms.Rotation>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    .SetComponentData<Unity.Transforms.Translation>()

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    .SetComponentData<Unity.Transforms.Rotation>()

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    System.Boolean boolean3 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(existingEntity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer = this.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		        ulong local25 = 0

		        System.Int32 length = .Length

		        if (length > 0)

		            T item = .Item
		              = .

		            System.Boolean boolean4 = .TryGetSyncedEntity(local5) //(Entity& entity)

		            if (boolean4 != False)

		                ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		                Unity.Entities.EntityManager entityManager7 = base.EntityManager

		                System.Boolean boolean5 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachSettings>(local5) //(Entity entity)

		                if (boolean5 != False)

		                    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleBuildingAttachSettings>()
		                endif
                        

		                if ( == 0)
                            goto INSN_18481A93A
                        endif

		                Unity.Entities.EntityManager entityManager9 = base.EntityManager

		                ProjectM.PrefabGUID componentData4 = .GetComponentData<ProjectM.PrefabGUID>(local5) //(Entity entity)
		                System.Int32 local44 = componentData4.GuidHash
		                System.Int32 local45 = componentData4.GuidHash

		                System.Boolean boolean6 = prefabLookupMap.TryGetValue()

		                if (boolean6 == False)
                            goto INSN_18481A8E4
                        endif

		                Unity.Entities.EntityManager entityManager10 = base.EntityManager
		                ulong local49 = 0

		                Unity.Entities.Entity entity = .Instantiate(local5) //(Entity srcEntity)

		                ..ctor(20, local49) //(Int32 initialCapacity, Allocator allocator)

		                this.StripComponentsRecursive(entity, local49) //(Entity entity, NativeList`1& componentTypesResult)

		                this.DestroyHiddenChildren(entity) //(Entity entity)

		                Unity.Entities.EntityManager entityManager11 = base.EntityManager
		                ulong local55 = 0

		                System.Boolean boolean7 = .AddComponentData<ProjectM.IsPreviewingPlacement>(entity, local55) //(Entity entity, T componentData)

		                Unity.Entities.EntityManager entityManager12 = base.EntityManager

		                System.Boolean boolean8 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>(entity) //(Entity entity)

		                if (boolean8 == False)
                            goto INSN_18481A7CB
                        endif

		                [instruction error - managed method being called is null]
		                  = boolean8.

		                Unity.Entities.EntityManager entityManager13 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> buffer2 = this.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()

		                System.Int32 int32 = this.Add()

		                INSN_18481A7CB:

		                Unity.Entities.EntityManager entityManager14 = base.EntityManager

		                System.Boolean boolean9 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(previewEntity) //(Entity entity)

		                if (boolean9 == False)
                            goto INSN_18481A876
                        endif

		                [instruction error - managed method being called is null]
		                  = boolean9.

		                Unity.Entities.EntityManager entityManager15 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer3 = this.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()

		                System.Int32 int322 = this.Add()

		                INSN_18481A876:

		                this.CreatePreviewForAttachedChildren()

		                Unity.Entities.EntityManager entityManager16 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer4 = this.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()

		                INSN_18481A8E4:

		                System.String string = this.ToString()

		                System.String string2 = System.String.Concat("Prefab with guid ", string, " does not exist!") //(String str0, String str1, String str2)

		                UnityEngine.Debug.LogError(string2) //(Object message)
		            endif
                    
		            local25 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void UpdatePreviewPosition(Unity.Physics.CollisionWorld& collisionWorld, ProjectM.PreviewPlacementBuff& buff)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 80 = 80
		System.Int32 100 = 100

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.Entity transformingEntity = buff.TransformingEntity

		System.Boolean boolean = this.Exists(transformingEntity) //(Entity entity)

		if (boolean == False)
		    Unity.Entities.Entity editingEntity = buff.EditingEntity
		    ulong local16 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (boolean != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.CastleBuilding.Placement.GetEditOptions.ForExistingEntity()
		    endif
            

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager
		    Unity.Entities.Entity previewEntity = buff.PreviewEntity

		    System.Boolean boolean2 = this.HasComponent<ProjectM.TileData>(previewEntity) //(Entity entity)

		    if (boolean2 == False)
                goto INSN_18481D7D0
            endif

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager
		    Unity.Entities.Entity previewEntity2 = buff.PreviewEntity

		    ProjectM.TileData componentData = this.GetComponentData<ProjectM.TileData>(previewEntity2) //(Entity entity)

		    ProjectM.TileBlob value = this.Value
		      = value.
		      = value.

		    if (value == local4)
                goto INSN_18481D7D0
            endif

		    ProjectM.TileBlob value2 = this.Value
		    ProjectM.TilePivotSettings pivotSettings = value2.PivotSettings

		    if (value2 == 0)
                goto INSN_18481D7AB
            endif

		    INSN_18481D7AB:

		    ProjectM.TileBlob value3 = this.Value

		    INSN_18481D7D0:

		    if (buff.AutoSnapToPoints == local4)
                goto INSN_18481DCB9
            endif

		    Unity.Entities.Entity singletonEntity = .GetSingletonEntity()
		    ulong local42 = 0

		    Unity.Entities.EntityManager entityManager5 = base.EntityManager

		    ProjectM.HybridCameraData componentData2 = this.GetComponentData<ProjectM.HybridCameraData>(local42) //(Entity entity)
		    ulong local45 = 0
		    this. = constant43
		      = componentData2.
		    this.m_StatePtr = pivotSettings
		      = componentData2.
		    this._Query.__seqno = constant43
		      = componentData2.
		    this._PrefabCollectionSystem = pivotSettings
		      = componentData2.
		    this._RequiredPrefabs = constant43
		      = componentData2.
		    this._ValidComponents = pivotSettings
		      = componentData2.
		    this. = constant43
		    System.Single single = componentData2.ViewMatrix.c1.y
		    this._SingletonEntityQuery_HybridCameraData_21 = single
		    System.Single single2 = componentData2.ViewMatrix.c2.y
		    this. = single2
		    System.Single single3 = componentData2.ViewMatrix.c3.y
		    this. = single3
		    System.Single single4 = componentData2.Position.y
		    this. = single4
		    System.Single single5 = componentData2.Rotation.z
		    this. = single5

		    UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		    ulong local52 = 0
		    System.Single single6 = mousePosition.z

		    [instruction error - managed method being called is null]
		      = single6.

		    ProjectM.Shared.Mathematics.Ray ray = this.ScreenPointToRay(local45) //(float3 position)

		    Unity.Mathematics.int2 int2 = ProjectM.Tiles.SpaceConversion.WorldToTile(this) //(float2 pos)
		    System.Int32 local58 = int2.x
		    local58 -= local52
		    System.Int32 0 = 0

		    [instruction error - managed method being called is null]
		    ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		    ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = local58.GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)

		    Unity.Collections.NativeList`1<Unity.Entities.Entity> entities = ProjectM.Tiles.TileModelSpatialLookupShared.GetEntities()
		    ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		    Unity.Entities.EntityManager entityManager6 = base.EntityManager
		    System.Int32 128 = 128
		    System.Single rotation = buff.Rotation
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.
		      = collisionWorld.

		    System.Boolean boolean3 = ProjectM.SnappingPointUtilities.TryFindSnappingPoint()

		    if (boolean3 == False)
                goto INSN_18481DCB9
            endif

		    Unity.Mathematics.quaternion rotation2 = entityManager6.Rotation

		    Unity.Mathematics.float3 position = entityManager6.Position

		    Unity.Mathematics.quaternion rotation3 = entityManager6.Rotation

		    System.Single angleFromQuaternion = ProjectM.Tiles.TileUtility.GetAngleFromQuaternion()
		    buff.Rotation = constant54

		    INSN_18481DCB9:

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity = entityManager6.GetComponentDataFromEntity<ProjectM.TileData>()
		    System.Boolean autoSnapToGrid = buff.AutoSnapToGrid
		    System.Single rotation4 = buff.Rotation

		    Unity.Mathematics.float3 snappedPosition = ProjectM.Tiles.TileUtility.GetSnappedPosition()
		    ulong local102 = 0
		    System.Single single7 = snappedPosition.z
		    System.Single rotation5 = buff.Rotation

		    UnityEngine.Quaternion quaternion = UnityEngine.Quaternion.Euler(single7, local102, rotation5) //(Single x, Single y, Single z)

		    if ( != local4)
                goto INSN_18481DDE4
            endif
		    Unity.Entities.Entity editingEntity2 = buff.EditingEntity
		    ulong local107 = 0

		    [instruction error - managed method being called is null]

		    [instruction error - managed method being called is null]

		    if (quaternion == 0)
                goto INSN_18481DE01
            endif
		    ulong local109 = 0

		    Unity.Entities.EntityManager entityManager7 = base.EntityManager

		    Unity.Transforms.Translation componentData3 = .GetComponentData<Unity.Transforms.Translation>(local109) //(Entity entity)

		    INSN_18481DDE4:

		    T value4 = .Value
		      = .

		    INSN_18481DE01:

		    if ( != local4)
                goto INSN_18481DEBD
            endif

		    if ( == local4)
                goto INSN_18481DEBD
            endif

		    T value5 = .Value
		else
		    ulong local115 = 0

		    Unity.Entities.EntityManager entityManager8 = base.EntityManager

		    Unity.Transforms.Translation componentData4 = .GetComponentData<Unity.Transforms.Translation>(local115) //(Entity entity)
		    ulong local119 = 0
		      = componentData4.

		    Unity.Entities.EntityManager entityManager9 = base.EntityManager

		    Unity.Transforms.Rotation componentData5 = this.GetComponentData<Unity.Transforms.Rotation>(local119) //(Entity entity)

		    [instruction error - managed method being called is null]
		endif
        

		INSN_18481DEBD:
		  = buff.
		System.Nullable`1<UnityEngine.Quaternion> lastRotation = buff.LastRotation

		if (componentData5 == local4)
            goto INSN_18481DF24
        endif

		System.Boolean boolean4 = UnityEngine.Quaternion.op_Equality()

		if (boolean4 == False)
            goto INSN_18481DF24
        endif

		System.Boolean boolean5 = .Equals(boolean4) //(Object other)

		if (boolean5 != False)
            goto INSN_18481E290
        endif

		INSN_18481DF24:
		ulong local128 = 0

		..ctor(boolean4) //(T value)
		buff.LastRotation = lastRotation
		buff. = local128

		..ctor()
		Unity.Entities.Entity previewEntity3 = buff.PreviewEntity
		ulong local131 = 0
		buff.LastSnappedPosition = lastRotation

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		Unity.Transforms.Translation componentData6 = .GetComponentData<Unity.Transforms.Translation>(local131) //(Entity entity)
		ulong local134 = 0
		  = componentData6.

		Unity.Entities.EntityManager entityManager11 = base.EntityManager

		Unity.Transforms.Rotation componentData7 = this.GetComponentData<Unity.Transforms.Rotation>(local134) //(Entity entity)

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager12 = base.EntityManager

		this.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager13 = base.EntityManager

		this.SetComponentData<Unity.Transforms.Rotation>()

		this..ctor()
		ulong local144 = 0
		System.Int32 3 = 3

		..ctor(local144, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.EntityManager entityManager14 = base.EntityManager

		ProjectM.PreviewPlacementBuffSystem.GetPreviewPositionsForAttachedChildrenRecursive()

		System.Int32 length = previewEntity3.Length

		if (length <= 0)
            goto INSN_18481E270
        endif

		T item = previewEntity3.Item
		  = .
		  = .

		Unity.Entities.EntityManager entityManager15 = base.EntityManager

		this.SetComponentData<Unity.Transforms.Translation>()

		Unity.Entities.EntityManager entityManager16 = base.EntityManager

		this.SetComponentData<Unity.Transforms.Rotation>()
		local4 += 1

		System.Int32 length2 = this.Length

		INSN_18481E270:

		this.Dispose()

		this.Dispose()

		INSN_18481E290:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void UpdatePreviewPositionsForAttachedChildren(Unity.Entities.Entity entityToMove, Unity.Transforms.Translation oldTranslation, Unity.Transforms.Rotation oldRotation, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> checkedEntities)
		ulong local7 = 0
		ulong local8 = 0
		ulong local9 = 0
		System.Int32 3 = 3

		..ctor(local9, 3) //(Int32 initialCapacity, Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager
		  = this.
		  = oldTranslation.

		ProjectM.PreviewPlacementBuffSystem.GetPreviewPositionsForAttachedChildrenRecursive()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item
		      = .
		      = .

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    this.SetComponentData<Unity.Transforms.Translation>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    this.SetComponentData<Unity.Transforms.Rotation>()
		    local8 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	static System.Void GetPreviewPositionsForAttachedChildrenRecursive(Unity.Entities.Entity parentEntity, Unity.Transforms.Translation oldTranslation, Unity.Transforms.Rotation oldRotation, Unity.Transforms.Translation newTranslation, Unity.Transforms.Rotation newRotation, Unity.Entities.EntityManager entityManager, Unity.Collections.NativeList`1<ProjectM.PreviewPlacementBuffSystem/TileModelData> tileModelsToMove, Unity.Collections.NativeHashSet`1<Unity.Entities.Entity> checkedEntities)
		ulong local8 = 0

		System.Boolean boolean = .Contains(parentEntity) //(T item)

		if (boolean == False)

		    System.Boolean boolean2 = .Add(parentEntity) //(T item)
		      = oldTranslation.
		      = newTranslation.

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()

		    ProjectM.Tiles.TileRotation tileRotationFromQuaternion2 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		    tileRotationFromQuaternion2 -= tileRotationFromQuaternion

		    ProjectM.Tiles.TileRotation tileRotation = ProjectM.Tiles.TileUtility.TileRotationFromInt()

		    System.Boolean boolean3 = tileRotationFromQuaternion2.HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(parentEntity) //(Entity entity)

		    if (boolean3 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer = tileRotationFromQuaternion2.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(parentEntity) //(Entity entity)
		        ulong local19 = 0

		        System.Int32 length = tileRotationFromQuaternion2.Length

		        if (length > 0)

		            T item = tileRotationFromQuaternion2.Item
		              = .

		            System.Boolean boolean4 = .TryGetSyncedEntity(local8) //(Entity& entity)

		            if (boolean4 != False)

		                ProjectM.CastleBuilding.CastleBuildingAttachSettings castleBuildingAttachSettings = ProjectM.CastleBuilding.CastleBuildingAttachSettings.Default()

		                System.Boolean boolean5 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachSettings>(local8) //(Entity entity)

		                if (boolean5 != False)

		                    ProjectM.CastleBuilding.CastleBuildingAttachSettings componentData = .GetComponentData<ProjectM.CastleBuilding.CastleBuildingAttachSettings>(local8) //(Entity entity)
		                endif
                        

		                Unity.Transforms.Translation componentData2 = .GetComponentData<Unity.Transforms.Translation>(local8) //(Entity entity)
		                ulong local29 = 0
		                  = oldTranslation.
		                ulong local30 = 0
		                  = componentData2.

		                System.Single eulerRotationFromTileRotation = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation(tileRotation) //(TileRotation tileRotation)

		                [instruction error - managed method being called is null]
		                  = componentData2.

		                Unity.Transforms.Rotation componentData3 = boolean2.GetComponentData<Unity.Transforms.Rotation>(local29) //(Entity entity)

		                ProjectM.Tiles.TileRotation tileRotationFromQuaternion3 = ProjectM.Tiles.TileUtility.GetTileRotationFromQuaternion()
		                tileRotationFromQuaternion3 += tileRotation

		                ProjectM.Tiles.TileRotation tileRotation2 = ProjectM.Tiles.TileUtility.TileRotationFromInt()
		                ulong local43 = 0

		                System.Single eulerRotationFromTileRotation2 = ProjectM.Tiles.TileUtility.GetEulerRotationFromTileRotation(tileRotation2) //(TileRotation tileRotation)
		                eulerRotationFromTileRotation = eulerRotationFromTileRotation2

		                tileRotation2.Add(local43) //(T& value)
		                ulong local48 = 0

		                ProjectM.PreviewPlacementBuffSystem.GetPreviewPositionsForAttachedChildrenRecursive()
		            endif
                    
		            local19 += 1

		            System.Int32 length2 = .Length
		        endif
                
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void InstantiateNetworkedChildrenAndStripPreview(Unity.Entities.Entity previewEntity)
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		this.SpawnNetworkedPrefabChildrenRecursive()
		System.Int32 3 = 3

		this..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.NestedEntitiesHelpers.TryGetNestedEntitiesWith<ProjectM.Tiles.TileModel>()

		System.Int32 length = entityManager.Length

		if (length > 0)

		    Unity.Entities.Entity item = entityManager.Item

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		    ulong local11 = 0

		    System.Boolean boolean = this.AddComponentData<ProjectM.IsPreviewingPlacement>(item, local11) //(Entity entity, T componentData)
		    local3 += 1

		    System.Int32 length2 = this.Length
		endif
        

		entityManager.Dispose()

		entityManager.Dispose()

		entityManager..ctor()

		this.StripComponentsRecursive()

		this.DestroyHiddenChildren(previewEntity) //(Entity entity)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void SpawnNetworkedPrefabChildrenRecursive(Unity.Entities.Entity parentEntity, Unity.Collections.NativeList`1<Unity.Entities.Entity> spawnedNestedEntities)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.Tiles.NetworkedPrefabChildren>(parentEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.Tiles.NetworkedPrefabChildren componentData = .GetComponentData<ProjectM.Tiles.NetworkedPrefabChildren>(parentEntity) //(Entity entity)

		    ProjectM.Tiles.NetworkedPrefabChildrenData value = .Value

		    if ( > local4)

		        ProjectM.Tiles.NetworkedPrefabData item = value.Item
		        Unity.Mathematics.quaternion rotationOffset = item.RotationOffset

		        Unity.Entities.Entity item2 = value.Item

		        Unity.Entities.EntityManager entityManager3 = base.EntityManager
		        ulong local24 = 0

		        Unity.Entities.Entity entity = .Instantiate(item2) //(Entity srcEntity)

		        Unity.Entities.EntityManager entityManager4 = base.EntityManager

		        .SetComponentData<Unity.Transforms.Translation>(entity, local24) //(Entity entity, T componentData)

		        Unity.Entities.EntityManager entityManager5 = base.EntityManager

		        .SetComponentData<Unity.Transforms.Rotation>()

		        .SetComponentData<Unity.Transforms.Rotation>()
		          = local18.
		          = local18.
		          = local18.

		        Unity.Entities.EntityManager entityManager6 = base.EntityManager

		        Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToParent>()

		        Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Parent>()
		        ulong local34 = 0

		        local34..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		        .AddComponents()

		        Unity.Entities.EntityManager entityManager7 = base.EntityManager

		        .SetComponentData<Unity.Transforms.LocalToParent>()

		        Unity.Entities.EntityManager entityManager8 = base.EntityManager

		        .SetComponentData<Unity.Transforms.Parent>()

		        Unity.Entities.EntityManager entityManager9 = base.EntityManager

		        System.Boolean boolean2 = .HasComponent<Unity.Entities.LinkedEntityGroup>(parentEntity) //(Entity entity)

		        Unity.Entities.EntityManager entityManager10 = base.EntityManager

		        if (boolean2 != False)

		            Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>()
		        else

		            Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> dynamicBuffer = this.AddBuffer<Unity.Entities.LinkedEntityGroup>()

		            [instruction error - managed method being called is null]

		            System.Int32 int32 = .Add(dynamicBuffer) //(T elem)
		        endif
                

		        [instruction error - managed method being called is null]

		        System.Int32 int322 = .Add(int32) //(T elem)

		        spawnedNestedEntities.Add()

		        this.SpawnNetworkedPrefabChildrenRecursive()
		        local4 += 1
		    endif
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void StripComponentsRecursive(Unity.Entities.Entity entity, Unity.Collections.NativeList`1<Unity.Entities.ComponentType>& componentTypesResult)
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 2 = 2

		Unity.Collections.NativeArray`1<Unity.Entities.ComponentType> componentTypes = this.GetComponentTypes()
		ulong local8 = 0

		componentTypesResult.Clear()

		if (componentTypes > 0)
		    System.Collections.Generic.HashSet`1<Unity.Entities.ComponentType> _ValidComponents = this._ValidComponents

		    System.Boolean boolean = _ValidComponents.Contains()

		    if (boolean == False)
		    else

		        componentTypesResult.Add()
		    endif
            
		    local3 += 1
		     += 8

		    if (local8 == 0)
                goto INSN_18481D2E8
            endif

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.ComponentType[] componentTypeArray = componentTypesResult.ToArray()

		    Unity.Entities.EntityArchetype entityArchetype = componentTypesResult.CreateArchetype(componentTypeArray) //(ComponentType[] types)

		    componentTypesResult.SetArchetype(entity, entityArchetype) //(Entity entity, EntityArchetype archetype)
		endif
        

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_18481D3DD
        endif
		ulong local23 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local23) //(Entity entity)

		System.Int32 length = this.Length

		if (length <= 0)
            goto INSN_18481D3DD
        endif

		Unity.Entities.LinkedEntityGroup item = this.Item

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_18481D399
        endif

		this.StripComponentsRecursive()

		INSN_18481D399:
		ulong local30 = 0

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = this.GetBuffer<Unity.Entities.LinkedEntityGroup>(local30) //(Entity entity)
		local3 += 1

		System.Int32 length2 = this.Length

		INSN_18481D3DD:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void DestroyHiddenChildren(Unity.Entities.Entity entity)
		ulong local2 = 0
		ulong local3 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.LinkedEntityGroup item = .Item

		        [instruction error - managed method being called is null]

		        if (item == 0)

		            Unity.Entities.EntityManager entityManager3 = base.EntityManager

		            System.Boolean boolean2 = .HasComponent<ProjectM.CastleBuilding.CastleBuildingHideInPreview>()

		            if (boolean2 != False)

		                Unity.Entities.EntityManager entityManager4 = base.EntityManager

		                ProjectM.Shared.DestroyUtility.Destroy()

		                Unity.Entities.EntityManager entityManager5 = base.EntityManager

		                Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()

		                .RemoveAt(local3) //(Int32 index)
		            endif
                    
		            local3 += 1

		            System.Int32 length2 = .Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	static System.Void DestroyPreviewBuffPreview(Unity.Entities.EntityManager entityManager, ProjectM.PreviewPlacementBuff& previewBuff)
		Unity.Entities.Entity previewEntity = previewBuff.PreviewEntity
		ulong local3 = 0
		ulong local4 = 0

		[instruction error - managed method being called is null]
		previewBuff.PreviewEntity = local3

		System.Boolean boolean = .Exists(previewEntity) //(Entity entity)

		if (boolean != False)
		    ulong local8 = 0

		    ProjectM.Shared.DestroyUtility.Destroy()

		    ..ctor(1, local8) //(Int32 capacity, Allocator allocator)

		    ProjectM.PreviewPlacementBuffSystem.DestroyCastleBuildingAttachedChildren()

		    .Dispose()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	static System.Void DestroyCastleBuildingAttachedChildren(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity parentEntity, Unity.Collections.NativeHashMap`2<Unity.Entities.Entity,System.Boolean> checkedEntities)
		ulong local4 = 0

		System.Boolean boolean = checkedEntities.ContainsKey(parentEntity) //(TKey key)

		if (boolean == False)

		    checkedEntities.Add(parentEntity, True) //(TKey key, TValue item)

		    System.Boolean boolean2 = checkedEntities.HasComponent<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(parentEntity) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer = checkedEntities.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>(parentEntity) //(Entity entity)

		        System.Int32 length = checkedEntities.Length

		        if (length > 0)

		            T item = checkedEntities.Item
		              = .

		            System.Boolean boolean3 = checkedEntities.TryGetSyncedEntity()

		            if (boolean3 != False)

		                ProjectM.Shared.DestroyUtility.Destroy()

		                ProjectM.PreviewPlacementBuffSystem.DestroyCastleBuildingAttachedChildren()

		                Unity.Entities.DynamicBuffer`1<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer> buffer2 = checkedEntities.GetBuffer<ProjectM.CastleBuilding.CastleBuildingAttachedChildrenBuffer>()
		            endif
                    
		            local4 += 1

		            System.Int32 length2 = checkedEntities.Length
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PreviewPlacementBuffSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.ComponentType[] local2 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.HybridCameraData>()
		local2[0] = componentType

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_HybridCameraData_21 = constant12
		return
		throw new System.NullReferenceException()


