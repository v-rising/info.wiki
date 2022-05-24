Type: TerrainManager


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Boolean get_IsWorldInitialized()

		if (this._ChunkDatabaseInitialized == False)
		    ulong local1 = 0
		    return local1
		endif
        

		System.Boolean isEmpty = .IsEmpty
		return isEmpty



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Boolean get_ChunkDatabaseInitialized()
		System.Boolean _ChunkDatabaseInitialized = this._ChunkDatabaseInitialized
		return _ChunkDatabaseInitialized



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Int32 get_WaitingForChunksToLoadOnStartupCount()
		System.Int32 _WaitingForChunksToLoadOnStartupCount = this._WaitingForChunksToLoadOnStartupCount
		return _WaitingForChunksToLoadOnStartupCount



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	ProjectM.Terrain.TerrainChunkLookup GetChunksAndComplete()

		this.Complete()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	ProjectM.Terrain.TerrainChunkLookup GetChunksAsync(Unity.Jobs.JobHandle& inputDeps)
		  = inputDeps.
		il2cppMethodInfo. = 
		  = inputDeps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle jobHandle)
		Unity.Jobs.JobHandle _InputJobHandle = this._InputJobHandle

		[instruction error - managed method being called is null]
		this._InputJobHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Entities.Entity> GetChunkMetadatas()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)
		this._IsServer = isServerWorld

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TerrainChunkLoadedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local7[1] = componentType2

		Unity.Entities.Entity entity = typeFromHandle2.CreateEntity(local7) //(ComponentType[] types)
		this._ChunkLoadedEventPrefab = entity

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local20 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local20[0] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'TerrainChunkMetadataLoadedEvent' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local20[1] = componentType4

		Unity.Entities.Entity entity2 = typeFromHandle4.CreateEntity(local20) //(ComponentType[] types)
		this._ChunkMetadataLoadedEventPrefab = entity2

		Unity.Entities.World world2 = base.World

		Unity.Scenes.SceneSystem existingSystem = world2.GetExistingSystem<Unity.Scenes.SceneSystem>()
		this._SceneSystem = existingSystem
		Unity.Entities.EntityQueryDesc[] local34 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		Unity.Entities.ComponentType[] local37 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkLoadedEvent>()
		local37[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadataLoadedEvent>()
		local37[1] = componentType6
		entityQueryDesc.Any = local37

		if (componentType6 != 0)
		    local34[0] = entityQueryDesc

		    [instruction error - managed method being called is null]
		    this._EventQuery = constant76
		    Unity.Entities.ComponentType[] local41 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		    local41[0] = componentType7

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		    local41[1] = componentType8

		    [instruction error - managed method being called is null]
		    this._ChunkMetadatasToInitializeQuery = constant84
		    Unity.Entities.ComponentType[] local45 = new Unity.Entities.ComponentType[4]

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkMetadata>()
		    local45[0] = componentType9

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		    local45[1] = componentType10

		    Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/StartedLoadingTag>()
		    local45[2] = componentType11

		    Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.TerrainManager/LoadedMetadataTag>()
		    local45[3] = componentType12

		    [instruction error - managed method being called is null]
		    this._NewLoadedMetadataQuery = constant96
		    Unity.Entities.ComponentType[] local51 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainTag>()
		    local51[0] = componentType13

		    Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.ChunkSceneId>()
		    local51[1] = componentType14

		    Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()
		    local51[2] = componentType15

		    [instruction error - managed method being called is null]
		    this._NewTerrainChunksQuery = constant106
		    Unity.Entities.ComponentType[] local56 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.AdditionalChunkScene>()
		    local56[0] = componentType16

		    Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>()
		    local56[1] = componentType17

		    [instruction error - managed method being called is null]
		    this._NewAdditionalScenesQuery = constant114
		    Unity.Entities.ComponentType[] local60 = new Unity.Entities.ComponentType[2]

		    Unity.Entities.ComponentType componentType18 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>()
		    local60[0] = componentType18

		    Unity.Entities.ComponentType componentType19 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.AdditionalChunkScene>()
		    local60[1] = componentType19

		    [instruction error - managed method being called is null]
		    this._UnregisteredAdditionalScenesQuery = constant122
		    Unity.Entities.ComponentType[] local64 = new Unity.Entities.ComponentType[3]

		    Unity.Entities.ComponentType componentType20 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.TerrainTag>()
		    local64[0] = componentType20

		    Unity.Entities.ComponentType componentType21 = Unity.Entities.ComponentType.Exclude<ProjectM.Terrain.ChunkSceneId>()
		    local64[1] = componentType21

		    Unity.Entities.ComponentType componentType22 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()
		    local64[2] = componentType22

		    [instruction error - managed method being called is null]
		    this._UnloadedTerrainChunksQuery = constant132
		    System.Int32 4 = 4

		    ..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		    this._LoadedTerrainChunkEntities = constant132
		    System.Int32 4 = 4

		    ..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		    this._LoadedTerrainChunkSceneEntities = constant132
		    System.Int32 4 = 4

		    ..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		    this._RegisteredAdditionalScenes = constant132
		    System.Int32 4 = 4

		    ..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		    this._TerrainChunkMetadatas = constant132
		    System.Int32 4 = 4

		    ..ctor(0x640, 4) //(Int32 capacity, Allocator allocator)
		    this._SubSceneMetadataEntities = constant132
		    System.Int32 4 = 4

		    ..ctor(256, 4) //(Int32 capacity, Allocator allocator)
		    this._WaitingForChunksToLoadOnStartup = constant132

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		    this._GameDataInitializedSingleton = constant151

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    SingletonAccessor`1<T> singletonAccessor2 = SingletonAccessor`1.Create()
		    this._RuntimeSettingsSingleton = constant155
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void UnloadChunk(ProjectM.Terrain.TerrainChunk terrainChunk)

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		this.TryUnloadChunkScene()

		ProjectM.Terrain.ChunkSceneId chunkSceneId2 = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType2 = chunkSceneId2.SceneType

		this.TryUnloadChunkScene()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void TryUnloadChunkScene(ProjectM.Terrain.ChunkSceneId chunkSceneId)
		ulong local2 = 0
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = .Exists(local2) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager
		        ulong local12 = 0

		        ProjectM.Shared.DestroyUtility.Destroy(entityManager2, local2, local12) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)
		        ProjectM.Terrain.ChunkSceneType sceneType2 = chunkSceneId.SceneType

		        System.Boolean boolean3 = .Remove()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void OnDestroy()

		.Complete()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Entities.World world = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world) //(World world)

		if (isEditorWorld == False)

		    System.Boolean boolean = .HasSingleton()

		    if (boolean == False)
                goto INSN_181C7FF3A
            endif
		endif
        

		base.CompleteDependency()

		.Complete()

		.Complete()
		ulong local10 = 0
		this._InputJobHandle = local10
		this._InputJobHandle.version = local10

		System.Int32 int32 = .Count()
		this._WaitingForChunksToLoadOnStartupCount = int32

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter != False)
            goto INSN_181C7FC00
        endif

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		this.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)

		INSN_181C7FC00:

		this.InitializeMetadatas()
		System.Int32 3 = 3

		..ctor(3) //(Allocator label)

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainChunkMetadata> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.TerrainChunkMetadata>()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.SceneReference> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.SceneReference>()

		Unity.Entities.BufferFromEntity`1<Unity.Scenes.ResolvedSectionEntity> bufferFromEntity = .GetBufferFromEntity<Unity.Scenes.ResolvedSectionEntity>()
		  = bufferFromEntity.
		Unity.Entities.EntityQuery _NewLoadedMetadataQuery = this._NewLoadedMetadataQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.TerrainManager/RegisterNewMetadatasJob>()

		this.HandleAdditionalScenes(local1) //(EntityCommandBuffer commandBuffer)

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.ChunkSceneId> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.ChunkSceneId>()
		Unity.Entities.EntityQuery _NewTerrainChunksQuery = this._NewTerrainChunksQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.TerrainManager/RegisterNewTerrainsJob>()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity> _LoadedTerrainChunkSceneEntities = this._LoadedTerrainChunkSceneEntities

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Terrain.LoadTerrainChunkRequest> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.Terrain.LoadTerrainChunkRequest>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity2.m_Cache

		Unity.Jobs.IJobExtensions.Run<ProjectM.Terrain.TerrainManager/UnregisterDeletedLoadRequestsJob>()

		Unity.Entities.EntityTypeHandle entityTypeHandle3 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Terrain.TerrainManager/RegisteredLoadedTerrainChunk>()
		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.ChunkSceneId,Unity.Entities.Entity> _LoadedTerrainChunkEntities = this._LoadedTerrainChunkEntities
		Unity.Entities.EntityQuery _UnloadedTerrainChunksQuery = this._UnloadedTerrainChunksQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.TerrainManager/UnregisterDeletedTerrainsJob>()

		Unity.Jobs.JobHandle dependency = .Dependency
		this._TerrainChunksJobHandle = constant65

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		[instruction error - managed method being called is null]

		.Dispose()

		INSN_181C7FF3A:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void HandleAdditionalScenes(Unity.Entities.EntityCommandBuffer commandBuffer)
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.AdditionalChunkScene> componentTypeHandle = .GetComponentTypeHandle<ProjectM.Terrain.AdditionalChunkScene>()
		Unity.Entities.EntityQuery _NewAdditionalScenesQuery = this._NewAdditionalScenesQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.TerrainManager/RegisterNewAdditionalChunksJob>()

		System.Int32 length = .Length

		if (length > 0)

		    T item = .Item

		    if (constant29 == local3)
		    endif
            

		    ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		    ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		    System.Boolean boolean = .ContainsKey()

		    if (boolean == False)
                goto INSN_181C7E5E9
            endif

		    T item2 = .Item
		      = .

		    this.TryLoadAdditionalScene()

		    INSN_181C7E5E9:
		    local3 += 1

		    System.Int32 length2 = .Length
		endif
        

		.Clear()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.Terrain.TerrainManager/RegisteredAdditionalScene>()
		Unity.Entities.EntityQuery _UnregisteredAdditionalScenesQuery = this._UnregisteredAdditionalScenesQuery

		Unity.Entities.JobChunkExtensions.Run<ProjectM.Terrain.TerrainManager/UnregisterDeletedAdditionalChunksJob>()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181C7E76F
        endif

		T item3 = .Item
		  = .

		System.Boolean boolean2 = .TryGetValue()

		if (boolean2 == False)
            goto INSN_181C7E754
        endif
		ulong local27 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		this.DestroyEntity(local27) //(Entity entity)

		INSN_181C7E754:
		local3 += 1

		System.Int32 length4 = .Length

		INSN_181C7E76F:

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Boolean IsCoordinateLoadingActive(ProjectM.Terrain.TerrainChunk chunk)

		if (constant1 == 0)
		endif
        

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .ContainsKey()
		return boolean



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void InitializeMetadatas()

		System.Boolean isEmptyIgnoreFilter = .IsEmptyIgnoreFilter

		if (isEmptyIgnoreFilter == False)

		    if (this._ChunkDatabaseInitialized != isEmptyIgnoreFilter)

		        UnityEngine.Debug.LogWarning("TerrainManager.InitializeMetadatas: I don't thunk we should hit here multiple times? Zec should look into it.") //(Object message)
		    endif
            
		    System.Int32 3 = 3

		    Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		    Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkMetadata> nativeArray2 = .ToComponentDataArray<ProjectM.Terrain.TerrainChunkMetadata>()

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    .AddComponent<ProjectM.Terrain.TerrainManager/ProcessedMetadataTag>()
		    ulong local13 = 0

		    if (constant34 <= 0)
                goto INSN_181C7E9EF
            endif
		    ulong local15 = 0
		    local11 += local15
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    .set_Item()
		    System.Int32 8 = 8
		    local13 += 1
		    local15 += 164

		    INSN_181C7E9EF:
		    ProjectM.Terrain.InitializeTerrainFlags initializeTerrainFlags = this.InitializeTerrainFlags
		    System.Int32 local17 = initializeTerrainFlags.value__
		    ulong local18 = 0

		    if (constant41 <= 0)
                goto INSN_181C7EC1C
            endif
		    ulong local19 = 0
		    ulong local20 = 0
		    local11 += local19
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .
		      = .

		    System.Boolean boolean = .ContainsKey()

		    if (boolean != False)
                goto INSN_181C7EB95
            endif

		    Unity.Entities.Entity orLoadSceneMetadataEntity = this.GetOrLoadSceneMetadataEntity()

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    System.Boolean boolean2 = .AddComponent<ProjectM.Terrain.TerrainManager/StartedLoadingTag>()

		    INSN_181C7EB95:

		    if (local17 == 0)
                goto INSN_181C7EBF4
            endif

		    Unity.Entities.Entity entity = this.TryLoadChunk()
		    ulong local33 = 0

		    [instruction error - managed method being called is null]

		    System.Boolean boolean3 = Unity.Entities.Entity.op_Inequality(entity, entity) //(Entity lhs, Entity rhs)

		    System.Boolean boolean4 = .Add()

		    INSN_181C7EBF4:
		    local18 += 1
		    local20 += 8
		    local19 += 164

		    INSN_181C7EC1C:

		    System.Int32 int32 = .Count()
		    this._WaitingForChunksToLoadOnStartupCount = int32
		    this._ChunkDatabaseInitialized = True
		    throw new System.MissingMethodException()
		    throw new System.MissingMethodException()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	Unity.Entities.Entity GetOrLoadSceneMetadataEntity(System.Boolean loadIfMissing, ProjectM.Terrain.SubSceneGUID subSceneGUID, System.Boolean& startedLoading, System.Int32 loadPriority)

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)

		    if (loadIfMissing != False)
		        Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem

		        Unity.Entities.Entity entity = _SceneSystem.LoadSceneAsync()

		        .set_Item()
		    endif
            
		    return local6
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	Unity.Entities.Entity TryLoadChunk(ProjectM.Terrain.TerrainChunk chunk, System.Boolean loadSynchronously)
		ulong local3 = 0

		ProjectM.Terrain.ChunkSceneId chunkSceneId = ProjectM.Terrain.ChunkSceneId.Create()
		ProjectM.Terrain.ChunkSceneType sceneType = chunkSceneId.SceneType

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)

		    System.Boolean boolean2 = .TryGetValue(chunk, local3) //(TKey key, TValue& item)

		    if (boolean2 != False)

		        if (this._IsServer != local3)

		            System.Boolean boolean3 = .HasSingleton()

		            if (boolean3 != False)
		                System.Int32 8 = 8
		                this._RuntimeSettingsSingleton = constant24
		                  = boolean3.
		                this._RuntimeSettingsSingleton = 
		                  = boolean3.
		                this._RuntimeSettingsSingleton = constant24
		                  = boolean3.
		                this._RuntimeSettingsSingleton = 
		                  = boolean3.
		                this._RuntimeSettingsSingleton = constant24
		                  = boolean3.
		                this._RuntimeSettingsSingleton = 
		                  = boolean3.
		                this._RuntimeSettingsSingleton = constant24
		                  = boolean3.
		                this._RuntimeSettingsSingleton = 

		                if (boolean3 == False)
		                    this._RuntimeSettingsSingleton = constant25
		                      = boolean3.
		                    this._RuntimeSettingsSingleton = 

		                    System.Boolean boolean4 = .HadLoadFile()
		                else
		                endif
                        
		                ulong local16 = 0

		                Unity.Entities.EntityManager entityManager = base.EntityManager

		                ProjectM.Terrain.TerrainChunkMetadata componentData = this.GetComponentData<ProjectM.Terrain.TerrainChunkMetadata>(local16) //(Entity entity)
		                  = componentData.
		                local16.m_value = constant27
		                ProjectM.Terrain.ChunkSceneType sceneType2 = componentData.SceneType
		                local16. = 
		                  = componentData.
		                local16. = sceneType2
		                System.Byte byte0012 = componentData.ChunkName.bytes.offset0016.byte0012
		                local16. = 
		                System.Byte byte00122 = componentData.ChunkName.bytes.offset0032.byte0012
		                local16. = byte0012
		                System.Byte byte00123 = componentData.ChunkName.bytes.offset0048.byte0012
		                local16. = byte00122
		                System.Byte byte00124 = componentData.ChunkName.bytes.offset0064.byte0012
		                local16. = byte00123
		                System.Byte byte00125 = componentData.ChunkName.bytes.offset0080.byte0012
		                local16. = byte00124
		                System.Byte byte00126 = componentData.ChunkName.bytes.offset0096.byte0012
		                System.Byte byte0124 = componentData.ChunkName.bytes.byte0124
		                local16. = byte00125
		                local16. = byte00126
		                local16. = byte0124
		                  = componentData.
		                System.Byte byte01242 = componentData.ChunkName.bytes.byte0124
		                this. = constant28
		                ProjectM.Terrain.ChunkSceneType sceneType3 = componentData.SceneType
		                this.m_StatePtr = byte00126
		                  = componentData.
		                this._InputJobHandle.version = sceneType3
		                System.Byte byte00127 = componentData.ChunkName.bytes.offset0016.byte0012
		                this._ChunkLoadedEventPrefab = byte00126
		                System.Byte byte00128 = componentData.ChunkName.bytes.offset0032.byte0012
		                this._EventQuery.__seqno = byte00127
		                System.Byte byte00129 = componentData.ChunkName.bytes.offset0048.byte0012
		                this._ChunkMetadatasToInitializeQuery.__seqno = byte00128
		                System.Byte byte001210 = componentData.ChunkName.bytes.offset0064.byte0012
		                this._NewLoadedMetadataQuery.__seqno = byte00129
		                System.Byte byte001211 = componentData.ChunkName.bytes.offset0080.byte0012
		                this._NewTerrainChunksQuery.__seqno = byte001210
		                System.Byte byte001212 = componentData.ChunkName.bytes.offset0096.byte0012
		                this._UnloadedTerrainChunksQuery.__seqno = byte001211
		                this._NewAdditionalScenesQuery.__seqno = byte001212
		                this._UnregisteredAdditionalScenesQuery.__seqno = byte01242

		                Unity.Entities.Entity entity = this.TryLoadScene()

		                Unity.Entities.EntityManager entityManager2 = base.EntityManager

		                System.Boolean boolean5 = this.AddComponent<ProjectM.Terrain.TerrainManager/StartedLoadingTag>(local3) //(Entity entity)

		                ProjectM.Terrain.ChunkSceneId chunkSceneId2 = ProjectM.Terrain.ChunkSceneId.Create()
		                ProjectM.Terrain.ChunkSceneType sceneType4 = chunkSceneId2.SceneType

		                this.TryLoadAdditionalScene()
		            else
		                ulong local44 = 0

		                [instruction error - managed method being called is null]
		            else
		            endif
                    
		            return local3



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void TryLoadAdditionalScene(ProjectM.Terrain.ChunkSceneId sceneId)
		ulong local2 = 0
		ProjectM.Terrain.ChunkSceneType sceneType = sceneId.SceneType

		System.Boolean boolean = .TryGetValue()

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    System.Boolean boolean2 = this.HasComponent<ProjectM.Terrain.AdditionalChunkScene>()

		    if (boolean2 != False)
		        ulong local8 = 0

		        Unity.Entities.EntityManager entityManager2 = base.EntityManager

		        ProjectM.Terrain.AdditionalChunkScene componentData = this.GetComponentData<ProjectM.Terrain.AdditionalChunkScene>(local8) //(Entity entity)
		        System.Boolean spawned = componentData.Spawned
		          = componentData.

		        if (this._IsServer != False)
		              = componentData.

		            if (spawned == False)

		                UnityEngine.Debug.LogError("Additional ChunkScenes might not work with Persistence right now. We need to look into it if we want to use them again.") //(Object message)

		                Unity.Entities.EntityManager entityManager3 = base.EntityManager

		                this.SetComponentData<ProjectM.Terrain.AdditionalChunkScene>()

		                System.Boolean boolean3 = .HasSingleton()

		                if (boolean3 != False)
		                endif
                        
		            endif
                    
		            ProjectM.Terrain.ChunkSceneType sceneType2 = sceneId.SceneType

		            Unity.Entities.Entity entity = this.TryLoadScene()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	Unity.Entities.Entity TryLoadScene(ProjectM.Terrain.LoadTerrainChunkRequest request, System.Boolean trimPersistentData, System.Boolean& startedLoadingMetadata, System.Boolean loadSynchronously)
		ulong local5 = 0
		  = request.
		startedLoadingMetadata.m_value = local5

		System.Boolean boolean = .TryGetValue()

		if (boolean == False)
		      = request.

		    Unity.Entities.Entity orLoadSceneMetadataEntity = this.GetOrLoadSceneMetadataEntity()
		    string  = "{il2cpp field on {'constant1' (constant value of type Cpp2IL.Core.Analysis.ResultModels.StackPointer)}, offset 0x77}" != local5 ? ", Synchronously" : ""

		    System.String string = System.String.Concat("", ", Synchronously") //(String str0, String str1)

		    System.String string2 = .ToString()

		    System.String string3 = System.String.Concat(string, ", GUID: ", string2) //(String str0, String str1, String str2)
		      = request.

		    if (this._IsServer == False)
		          = request.
		    else
		          = request.
		    endif
            

		    System.String string4 = System.String.Format()

		    System.String string5 = System.String.Concat()

		    UnityEngine.Debug.Log(string5) //(Object message)

		    Unity.Entities.EntityManager entityManager = base.EntityManager
		    ulong local23 = 0

		    Unity.Entities.Entity entity = this.Instantiate(orLoadSceneMetadataEntity) //(Entity srcEntity)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager
		      = request.

		    System.Boolean boolean2 = this.AddComponentData<ProjectM.Terrain.LoadTerrainChunkRequest>(entity, local23) //(Entity entity, T componentData)
		    System.Boolean _IsServer = this._IsServer
		    Unity.Scenes.SceneSystem _SceneSystem = this._SceneSystem

		    _SceneSystem.LoadSceneAsync(entity, local23) //(Entity sceneEntity, LoadParameters parameters)
		    Unity.Entities.PostLoadCommandBuffer postLoadCommandBuffer = new Unity.Entities.PostLoadCommandBuffer()

		    postLoadCommandBuffer..ctor()
		    System.Int32 1 = 1

		    postLoadCommandBuffer..ctor(4, 1) //(Allocator label, PlaybackPolicy playbackPolicy)
		    postLoadCommandBuffer.CommandBuffer = constant47

		    Unity.Entities.Entity entity2 = .CreateEntity()
		      = request.

		    .AddComponent<ProjectM.Terrain.LoadTerrainChunkRequest>()

		    .AddComponent<ProjectM.LoadToTargetWorld>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<Unity.Entities.PostLoadCommandBuffer>(entityManager3, entity, postLoadCommandBuffer) //(EntityManager manager, Entity entity, T componentData)

		    .set_Item(entity, entity) //(TKey key, TValue value)
		    return entity
		endif
        
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	static Unity.Entities.Entity LoadChunkCustom(Unity.Scenes.SceneSystem sceneSystem, ProjectM.Terrain.LoadTerrainChunkRequest loadTerrainChunkRequest, ProjectM.LoadToTargetWorld loadToTargetWorld, Unity.Entities.SceneLoadFlags customFlags)
		System.Int32 local4 = customFlags.value__
		ulong local5 = 0
		  = loadTerrainChunkRequest.

		Unity.Entities.Entity entity = sceneSystem.LoadSceneAsync()

		Unity.Entities.EntityManager entityManager = sceneSystem.EntityManager
		  = loadTerrainChunkRequest.

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.LoadTerrainChunkRequest>()
		Unity.Entities.PostLoadCommandBuffer postLoadCommandBuffer = new Unity.Entities.PostLoadCommandBuffer()

		postLoadCommandBuffer..ctor()
		ulong local16 = 0
		System.Int32 4 = 4
		System.Int32 1 = 1

		..ctor(4, 1) //(Allocator label, PlaybackPolicy playbackPolicy)
		postLoadCommandBuffer.CommandBuffer = local16

		Unity.Entities.Entity entity2 = .CreateEntity()
		  = loadTerrainChunkRequest.

		.AddComponent<ProjectM.Terrain.LoadTerrainChunkRequest>()

		.AddComponent<ProjectM.LoadToTargetWorld>(entity2, loadToTargetWorld) //(Entity e, T component)

		Unity.Entities.EntityManager entityManager2 = sceneSystem.EntityManager

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<Unity.Entities.PostLoadCommandBuffer>(entityManager2, entity, postLoadCommandBuffer) //(EntityManager manager, Entity entity, T componentData)
		return entity
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainManager
	System.Void OnCreateForCompiler()

		base..ctor()
		return


