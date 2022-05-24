Type: RoofTestSceneBootstrap


	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void OnEnable()
		ulong local1 = 0
		ulong local3 = 0
		System.Int32 32 = 32

		Unity.Entities.World world = ProjectM.CustomWorldSpawning.SpawnAndSetupBasicWorld(32, local3, True) //(WorldType worldType, String customName, Boolean registerUpdateAndRenderInPlayerLoop)
		this._World = world
		Unity.Entities.BlobAssetStore blobAssetStore = new Unity.Entities.BlobAssetStore()

		blobAssetStore..ctor()
		this._BlobAssetStore = blobAssetStore
		Unity.Entities.World _World = this._World
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore
		ProjectM.TemporaryConversionSettings temporaryConversionSettings = new ProjectM.TemporaryConversionSettings()

		temporaryConversionSettings..ctor(_World, 4, _BlobAssetStore) //(World destinationWorld, ConversionFlags conversionFlags, BlobAssetStore blobAssetStore)
		UnityEngine.GameObject roofBootstrapPrefab = this.RoofBootstrapPrefab

		Unity.Entities.Entity entity = Unity.Entities.GameObjectConversionUtility.ConvertGameObjectHierarchy(roofBootstrapPrefab, temporaryConversionSettings) //(GameObject root, GameObjectConversionSettings settings)
		Unity.Entities.World _World2 = this._World

		_World2.Update()
		Unity.Entities.World _World3 = this._World

		ProjectM.PrefabCollectionSystem existingSystem = _World3.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem._PrefabGuidToEntityMap

		System.Int32 int32 = .Count()

		System.String string = System.String.Format("Converted {0} Prefabs", int32) //(String format, Object arg0)

		UnityEngine.Debug.Log(string) //(Object message)

		this.RespawnRoof()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void OnDisable()
		Unity.Entities.World _World = this._World

		Unity.Entities.ScriptBehaviourUpdateOrder.RemoveWorldFromCurrentPlayerLoop(_World) //(World world)
		Unity.Entities.World _World2 = this._World

		System.Boolean isCreated = _World2.IsCreated

		if (isCreated != False)
		    Unity.Entities.World _World3 = this._World

		    _World3.Dispose()
		endif
        
		Unity.Entities.BlobAssetStore _BlobAssetStore = this._BlobAssetStore

		_BlobAssetStore.Dispose()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void Update()
		ulong local3 = 0
		System.Int32 114 = 114

		System.Boolean keyDownInt = UnityEngine.Input.GetKeyDownInt(114) //(KeyCode key)

		if (keyDownInt != False)

		    this.RespawnRoof()
		endif
        

		if ( == local3)
            goto INSN_18455C2F4
        endif

		ProjectM.Roofs.RoofCategoryType value = .Value

		if (value == this.RoofCategory)
            goto INSN_18455C2F4
        endif

		this.RespawnRoof()

		INSN_18455C2F4:
		ulong local10 = 0

		System.Boolean mouseButtonDown = UnityEngine.Input.GetMouseButtonDown(local10) //(Int32 button)

		if (mouseButtonDown == False)
            goto INSN_18455C4CF
        endif

		UnityEngine.GameObject gameObject = UnityEngine.GameObject.Find("Camera") //(String name)

		UnityEngine.Camera component = gameObject.GetComponent<UnityEngine.Camera>()

		UnityEngine.Vector3 mousePosition = UnityEngine.Input.mousePosition
		System.Single single = mousePosition.z

		UnityEngine.Ray ray = single.ScreenPointToRay()

		UnityEngine.Vector3 up = UnityEngine.Vector3.up
		ulong local22 = 0

		UnityEngine.Vector3 zero = UnityEngine.Vector3.zero

		single..ctor(local22, null) //(Vector3 inNormal, Vector3 inPoint)

		System.Boolean boolean = single.Raycast(local22, null) //(Ray ray, Single& enter)

		if (boolean == False)
            goto INSN_18455C4BF
        endif

		[instruction error - managed method being called is null]
		  = boolean.

		[instruction error - managed method being called is null]
		  = boolean.
		  =  * .
		System.Single local31 =  / 5
		  = local31 * .
		System.Single local32 = local31 / 5

		if (single >= 1.1210387714598537E-44)
            goto INSN_18455C4BF
        endif

		if (boolean >= True)
            goto INSN_18455C4BF
        endif
		System.Int32[] tiles = this.Tiles
		System.Boolean local34 = "{il2cpp array field local33->}" != 1
		tiles[0] = local34

		this.RespawnRoof()

		INSN_18455C4BF:

		INSN_18455C4CF:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void RespawnRoof()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		Unity.Entities.World _World = this._World

		ProjectM.GameDataSystem existingSystem = _World.GetExistingSystem<ProjectM.GameDataSystem>()
		Unity.Entities.World _World2 = this._World

		ProjectM.PrefabCollectionSystem existingSystem2 = _World2.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		ProjectM.Roofs.RoofCategoryType roofCategory = this.RoofCategory

		..ctor(roofCategory) //(T value)
		this._SpawnedRoofCategory = local2
		Unity.Collections.NativeHashMap`2<System.Int32,Unity.Entities.Entity> RoofCategoryLookupMap = existingSystem.<RoofCategoryLookupMap>k__BackingField
		ProjectM.Roofs.RoofCategoryType roofCategory2 = this.RoofCategory

		Unity.Entities.Entity item = .Item
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> _PrefabGuidToEntityMap = existingSystem2._PrefabGuidToEntityMap
		Unity.Entities.World _World3 = this._World

		Unity.Entities.EntityManager entityManager = _World3.EntityManager
		System.Collections.Generic.List`1<Unity.Entities.Entity> _RoofEntities = this._RoofEntities

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)

		    .DestroyEntity(local1) //(Entity entity)
		endif
        
		local2 += 1
		ulong local21 = 0

		.Dispose()

		if (local2 != 0)
            goto INSN_18455C160
        endif

		if (local2 == 0)
            goto INSN_18455B85A
        endif
		System.Int32 -1 = 4294967295

		INSN_18455B85A:

		.Clear()

		ProjectM.Roofs.RoofCategory componentData = .GetComponentData<ProjectM.Roofs.RoofCategory>(item) //(Entity entity)

		Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofRootBlobElement> buffer = .GetBuffer<ProjectM.Roofs.RoofRootBlobElement>()

		Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofTileVariations> buffer2 = .GetBuffer<ProjectM.Roofs.RoofTileVariations>()
		ulong local28 = 0
		System.Int32 0x1000000 = 3

		..ctor(0x1000000) //(Allocator allocator)
		System.Int64 local29 = 1

		while (local29 > 0)
		    System.UInt32 local30 = local29 - 1

		    if (local30 < 0x1000000)
		        System.Boolean local31 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1
		    else
		    endif
            
		    System.Boolean local32 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    if (local32 >= 0x1000000)
                goto INSN_18455BA65
            endif
		    System.Boolean local33 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BA65:

		    if (local29 >= 0x1000000)
                goto INSN_18455BA89
            endif
		    System.Boolean local34 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BA89:

		    if (local21 == 0)
                goto INSN_18455BAC5
            endif

		    if (local21 == 0)
                goto INSN_18455BAC5
            endif

		    if (local21 >= 0x1000000)
                goto INSN_18455BAC5
            endif
		    System.Boolean local35 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BAC5:

		    if (local21 == 0)
                goto INSN_18455BB00
            endif

		    if (local21 == 0)
                goto INSN_18455BB00
            endif

		    if (local21 >= 0x1000000)
                goto INSN_18455BB00
            endif
		    System.Boolean local36 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BB00:

		    if (local21 == 0)
                goto INSN_18455BB42
            endif

		    if (local21 == 0)
                goto INSN_18455BB42
            endif

		    if (local21 >= 0x1000000)
                goto INSN_18455BB42
            endif
		    System.Boolean local37 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BB42:

		    if (local21 == 0)
                goto INSN_18455BB85
            endif

		    if (local21 == 0)
                goto INSN_18455BB85
            endif

		    if (local21 >= 0x1000000)
                goto INSN_18455BB85
            endif
		    local29 += 18446744073709551608
		    System.Boolean local38 = "{il2cpp field on {'constant52' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x20}" == 1

		    INSN_18455BB85:

		    System.Boolean boolean2 = .TryGetBlobTypes(local28, local28, local21) //(TileBlobType& blobType, TileBlobRootType& rootType, OrthogonalRotation& rootRotationOffset)

		    if (boolean2 == False)
                goto INSN_18455BCC5
            endif

		    ProjectM.Roofs.RoofRootBlobElement item2 = .Item

		    if (item2 == 0)
                goto INSN_18455BC6B
            endif
		    System.Int32 local41 = item2.VariationStart

		    ProjectM.Roofs.RoofTileVariations item3 = .Item
		    ProjectM.PrefabGUID local45 = item3.PrefabGUID

		    ProjectM.Terrain.OrthogonalRotation orthogonalRotation = ProjectM.Terrain.OrthogonalRotationExtension.AddRotation()

		    .Add()

		    INSN_18455BC6B:
		    ulong local47 = 0

		    [instruction error - managed method being called is null]

		    .Add(local28) //(T& value)

		    INSN_18455BCC5:

		    System.String string = System.String.Format("Invalid Configuration {0}", local21) //(String format, Object arg0)

		    UnityEngine.Debug.Log(string) //(Object message)
		    local29 += 1
		endwhile
        
		goto INSN_18455BD1D
        
		local21 += 1
		local29 += 8

		Unity.Collections.NativeArray`1/Enumerator<T> enumerator2 = .GetEnumerator()

		System.Boolean boolean3 = .MoveNext()

		if (boolean3 == False)
            goto INSN_18455C0E4
        endif

		T current = .Current
		  = .
		ulong local58 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (current != 0)
            goto INSN_18455BE5B
        endif

		System.Boolean boolean4 = .TryGetValue(local28, local2) //(TKey key, TValue& item)

		if (boolean4 == False)
            goto INSN_18455BE5B
        endif

		Unity.Entities.Entity entity = .Instantiate(local2) //(Entity srcEntity)

		INSN_18455BE5B:
		ulong local63 = 0

		[instruction error - managed method being called is null]
		System.Int32 local65 = entity.Index
		System.Int32 local66 = entity.Index

		[instruction error - managed method being called is null]

		if (entity != 0)
            goto INSN_18455BED8
        endif

		System.String string2 = System.String.Format("Missing Prefab for RoofType {0}", local67) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string2) //(Object message)

		INSN_18455BED8:

		System.String string3 = System.String.Format("Invalid PrefabGUID {0}", string2) //(String format, Object arg0)

		UnityEngine.Debug.LogError(string3) //(Object message)

		[instruction error - managed method being called is null]

		Unity.Entities.Entity entity2 = .CreateEntity()

		System.Boolean boolean5 = .AddComponentData<ProjectM.Roofs.RoofTileData>()

		System.Boolean boolean6 = .AddComponent<Unity.Transforms.Translation>(entity2) //(Entity entity)

		System.Boolean boolean7 = .AddComponent<Unity.Transforms.Rotation>(entity2) //(Entity entity)

		.Add(entity2) //(T item)

		.SetComponentData<Unity.Transforms.Translation>(entity2, local28) //(Entity entity, T componentData)

		.SetComponentData<Unity.Transforms.Rotation>()

		System.String debugName = UnsafeEntityManagerUtility.GetDebugName(entityManager, entity2) //(EntityManager entityManager, Entity entity)

		INSN_18455C0E4:

		.Dispose()

		if (local28 != 0)
            goto INSN_18455C20D
        endif

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_18455C160:



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	static Unity.Collections.NativeList`1<ProjectM.Roofs.RoofTestSceneBootstrap/RoofData> CalculateRoofsToSpawn(System.Int32 width, System.Int32 height, System.Int32[] tiles, Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofRootBlobElement> rootBlobs, Unity.Entities.DynamicBuffer`1<ProjectM.Roofs.RoofTileVariations> tileVariations, Unity.Collections.Allocator allocator)

		..ctor()
		ulong local7 = 0

		if (tiles > 0)

		    while (height > 0)
		        System.Int32 local8 = local7 * height
		          = rootBlobs.

		        if (local8 < "Invalid Configuration {0}")

		            if ( == 1)
		                System.Int32 1 = 1
		                System.Int32 -1 = 4294967295
		                 += 
		                 += 

		                if (1 < "Invalid Configuration {0}")
		                    System.Boolean local10 =  == 1
		                else
		                    ulong local11 = 0
		                endif
                        
		                System.Int32 local12 = local8 + 1
		                System.Int32 local14 = local8 - 1
		                System.Boolean local16 =  == 1

		                if (-1 >= "Invalid Configuration {0}")
                            goto INSN_18455AA06
                        endif
		                System.Boolean local18 =  == 1

		                INSN_18455AA06:

		                if (local12 >= "Invalid Configuration {0}")
                            goto INSN_18455AA2D
                        endif
		                System.Int32 local20 = local8 + 1
		                System.Boolean local22 =  == 1

		                INSN_18455AA2D:
		                ulong local23 = 0

		                if (local11 == 0)
                            goto INSN_18455AA67
                        endif

		                if (local23 == 0)
                            goto INSN_18455AA67
                        endif

		                if (1 <= 0)
                            goto INSN_18455AA67
                        endif
		                System.Boolean local25 =  == 1

		                INSN_18455AA67:
		                ulong local26 = 0

		                if (local11 == 0)
                            goto INSN_18455AAA1
                        endif

		                if (local26 == 0)
                            goto INSN_18455AAA1
                        endif

		                if (width >= "Invalid Configuration {0}")
                            goto INSN_18455AAA1
                        endif
		                 += 1
		                System.Boolean local28 =  == 1

		                INSN_18455AAA1:
		                ulong local29 = 0

		                if (local29 == 0)
                            goto INSN_18455AAE1
                        endif

		                if (local29 == 0)
                            goto INSN_18455AAE1
                        endif

		                if (-1 <= 0)
                            goto INSN_18455AAE1
                        endif
		                System.Boolean local31 =  == 1

		                INSN_18455AAE1:

		                if (-1 == 0)
                            goto INSN_18455AB21
                        endif

		                if (-1 == 0)
                            goto INSN_18455AB21
                        endif

		                if ( >= "Invalid Configuration {0}")
                            goto INSN_18455AB21
                        endif
		                 += 1
		                System.Boolean local34 =  == 1

		                INSN_18455AB21:

		                System.Boolean boolean = .TryGetBlobTypes(-1, 1, -1) //(TileBlobType& blobType, TileBlobRootType& rootType, OrthogonalRotation& rootRotationOffset)

		                if (boolean == False)
                            goto INSN_18455AC01
                        endif

		                ProjectM.Roofs.RoofRootBlobElement item = .Item

		                if (item == 0)
                            goto INSN_18455ABC4
                        endif
		                System.Int32 local39 = item.VariationStart

		                ProjectM.Roofs.RoofTileVariations item2 = item.Item
		                ProjectM.PrefabGUID local42 = item2.PrefabGUID

		                ProjectM.Terrain.OrthogonalRotation orthogonalRotation = ProjectM.Terrain.OrthogonalRotationExtension.AddRotation()

		                item.Add()

		                INSN_18455ABC4:
		                ulong local44 = 0

		                [instruction error - managed method being called is null]

		                local44.Add()

		                INSN_18455AC01:

		                System.String string = System.String.Format("Invalid Configuration {0}", orthogonalRotation) //(String format, Object arg0)

		                UnityEngine.Debug.Log(string) //(Object message)
		            endif
                    
		            local8 += 1
		            local8 += local8
		        endwhile
                
		        goto INSN_18455ACA9
                
		        local7 += 1
		    endwhile
            
		    goto INSN_18455AC6E
            
		endif
        
		width.m_value = 
		return width

		INSN_18455ACA9:
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void OnDrawGizmos()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0

		if (this.FloorGizmoMode != local1)
		    System.Int32[] tiles = this.Tiles
		    System.Int32 0 = 0
		    System.Int32 int32 = tiles[]
		    ProjectM.Roofs.RoofTestSceneBootstrap/FloorMode floorGizmoMode = this.FloorGizmoMode

		    if (floorGizmoMode != 2)

		        if (floorGizmoMode == 1)

		            if (int32 != floorGizmoMode)

		                UnityEngine.Color red = UnityEngine.Color.red
		            else

		                UnityEngine.Color green = UnityEngine.Color.green
		            else

		                if (int32 != 1)

		                    UnityEngine.Color red2 = UnityEngine.Color.red
		                else

		                    UnityEngine.Color green2 = UnityEngine.Color.green
		                endif
                        

		                UnityEngine.Gizmos.set_color()

		                UnityEngine.Gizmos.DrawCube()
		            endif
                    
		            local2 += 1
		            local2 += 1
		            local2 += 8

		            UnityEngine.Color white = UnityEngine.Color.white

		            UnityEngine.Gizmos.set_color()
		        endif
                

		        if (this.RoofGizmoMode == local2)
                    goto INSN_18455B1E6
                endif
		        Unity.Entities.World _World = this._World

		        if (_World == 0)
                    goto INSN_18455B1E6
                endif

		        System.Boolean isCreated = _World.IsCreated

		        if (isCreated == False)
                    goto INSN_18455B1E6
                endif
		        System.Collections.Generic.List`1<Unity.Entities.Entity> _RoofEntities = this._RoofEntities

		        System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		        System.Boolean boolean = .MoveNext()

		        if (boolean == False)
                    goto INSN_18455B1B8
                endif
		        Unity.Entities.World _World2 = this._World

		        Unity.Entities.EntityManager entityManager = _World2.EntityManager

		        System.Boolean boolean2 = .HasComponent<ProjectM.PrefabGUID>(local1) //(Entity entity)
		        ProjectM.Roofs.RoofTestSceneBootstrap/WireframeRoofMode roofGizmoMode = this.RoofGizmoMode

		        if (roofGizmoMode != 1)
                    goto INSN_18455B052
                endif

		        if (boolean2 == False)
                    goto INSN_18455B057
                endif

		        INSN_18455B052:

		        if (roofGizmoMode != 2)
                    goto INSN_18455AFF0
                endif

		        INSN_18455B057:
		        Unity.Entities.World _World3 = this._World

		        Unity.Entities.EntityManager entityManager2 = _World3.EntityManager

		        Unity.Transforms.Translation componentData = .GetComponentData<Unity.Transforms.Translation>()
		          = componentData.
		        Unity.Entities.World _World4 = this._World

		        Unity.Entities.EntityManager entityManager3 = _World4.EntityManager

		        Unity.Transforms.Rotation componentData2 = .GetComponentData<Unity.Transforms.Rotation>()
		        Unity.Entities.World _World5 = this._World

		        Unity.Entities.EntityManager entityManager4 = _World5.EntityManager

		        ProjectM.Roofs.RoofTileData componentData3 = .GetComponentData<ProjectM.Roofs.RoofTileData>(local1) //(Entity entity)

		        [instruction error - managed method being called is null]

		        UnityEngine.Vector3 eulerAngles = .eulerAngles
		        ProjectM.Roofs.RoofCategoryType local54 = componentData3.RoofCategory

		        ProjectM.Terrain.OrthogonalRotation orthogonalRotation = ProjectM.Terrain.OrthogonalRotationExtension.SubtractRotation()
		        System.Int32 local57 = orthogonalRotation.value__

		        ProjectM.Roofs.TileBlobUtilities.DrawWireframe()

		        INSN_18455B1B8:

		        .Dispose()

		        if (local58 != 0)
                    goto INSN_18455B23A
                endif

		        INSN_18455B1E6:
		        return
		        throw new System.IndexOutOfRangeException()

		        INSN_18455B23A:



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void OnDrawGizmosSelected()

		this.OnDrawGizmos()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Roofs.RoofTestSceneBootstrap
	System.Void .ctor()
		System.Collections.Generic.List`1<Unity.Entities.Entity> list = new System.Collections.Generic.List`1<Unity.Entities.Entity>()

		list..ctor()
		this._RoofEntities = list
		this.RoofGizmoMode = 2
		this.FloorGizmoMode = 2
		System.Int32[] local2 = new System.Int32[64]

		local2 = new System.Int32[] {0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 1, 0, 0, 0, 0, 0, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0}
		this.Tiles = local2

		base..ctor()
		return


