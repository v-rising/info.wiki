Type: UpdateTilePositionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Int32 get_RegisteredSharedComponentIndex()
		System.Int32 RegisteredSharedComponentIndex = this.<RegisteredSharedComponentIndex>k__BackingField
		return RegisteredSharedComponentIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void set_RegisteredSharedComponentIndex(System.Int32 value)
		this.<RegisteredSharedComponentIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Int32 get_UnregisteredSharedComponentIndex()
		System.Int32 UnregisteredSharedComponentIndex = this.<UnregisteredSharedComponentIndex>k__BackingField
		return UnregisteredSharedComponentIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void set_UnregisteredSharedComponentIndex(System.Int32 value)
		this.<UnregisteredSharedComponentIndex>k__BackingField = value
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate> GetManualDirtyEventsQueueAndComplete()

		this.Complete()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate> GetManualDirtyEventsQueue(Unity.Jobs.JobHandle& queueDeps)
		  = queueDeps.
		il2cppMethodInfo. = 
		  = queueDeps.
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void AddWriterDeps(Unity.Jobs.JobHandle inputDeps)
		Unity.Jobs.JobHandle _WriterHandle = this._WriterHandle

		[instruction error - managed method being called is null]
		Unity.Jobs.JobHandle _ReaderHandle = this._ReaderHandle
		this._WriterHandle = constant1

		[instruction error - managed method being called is null]
		this._ReaderHandle = constant8
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void AddReaderDeps(Unity.Jobs.JobHandle inputDeps)
		Unity.Jobs.JobHandle _ReaderHandle = this._ReaderHandle

		[instruction error - managed method being called is null]
		this._ReaderHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local3[0] = componentType

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'TileModelRegistrationState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local3[1] = componentType2

		Unity.Entities.Entity entity = typeFromHandle2.CreateEntity(local3) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local16 = new Unity.Entities.ComponentType[2]

		System.Type typeFromHandle3 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle3) //(Type type)
		local16[0] = componentType3

		System.Type typeFromHandle4 = System.Type.GetTypeFromHandle({'TileModelRegistrationState' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle4) //(Type type)
		local16[1] = componentType4

		Unity.Entities.Entity entity2 = typeFromHandle4.CreateEntity(local16) //(ComponentType[] types)

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		this.SetSharedComponentData<ProjectM.TileModelRegistrationState>()

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		ulong local31 = 0

		this.SetSharedComponentData<ProjectM.TileModelRegistrationState>(entity2, local31) //(Entity entity, T componentData)

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		System.Int32 sharedComponentDataIndex = this.GetSharedComponentDataIndex<ProjectM.TileModelRegistrationState>(entity) //(Entity entity)
		this.<RegisteredSharedComponentIndex>k__BackingField = sharedComponentDataIndex

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Int32 sharedComponentDataIndex2 = this.GetSharedComponentDataIndex<ProjectM.TileModelRegistrationState>(entity2) //(Entity entity)
		this.<UnregisteredSharedComponentIndex>k__BackingField = sharedComponentDataIndex2
		System.Int32 4 = 4

		this..ctor(4) //(Allocator allocator)
		this._Tasks = 
		System.Int32 4 = 4

		this..ctor(4) //(Allocator allocator)
		this._ManualDirtyEvents = 

		Unity.Entities.World world = base.World

		ProjectM.DirtyTileBoundsManager existingSystem = world.GetExistingSystem<ProjectM.DirtyTileBoundsManager>()
		this._DirtyTileBoundsManager = existingSystem

		Unity.Entities.World world2 = base.World

		System.Boolean isEditorWorld = ProjectM.WorldUtility.IsEditorWorld(world2) //(World world)

		if (isEditorWorld != False)
		    Unity.Entities.EntityQueryDesc[] local47 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.ComponentType[] local48 = new Unity.Entities.ComponentType[6]

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		    local48[0] = componentType5

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		    local48[1] = componentType6

		    Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForTransform>()
		    local48[2] = componentType7

		    Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		    local48[3] = componentType8

		    Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.Exclude<ProjectM.Tiles.DisabledTileModel>()
		    local48[4] = componentType9

		    Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.Exclude<ProjectM.Network.DisabledDueToTimeout>()
		    local48[5] = componentType10
		    System.Int32 2 = 2

		    Unity.Entities.EntityQueryDesc entityQueryDesc = SystemUtilities.CreateEntityQueryDesc(2, local48) //(EntityQueryOptions options, ComponentType[] componentTypes)

		    if (entityQueryDesc != 0)

		        if (entityQueryDesc == 0)
                    goto INSN_1827A770A
                endif
		    endif
            
		else
		    Unity.Entities.EntityQueryDesc[] local57 = new Unity.Entities.EntityQueryDesc[1]
		    Unity.Entities.ComponentType[] local58 = new Unity.Entities.ComponentType[7]

		    Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.LocalToWorld>()
		    local58[0] = componentType11

		    Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		    local58[1] = componentType12

		    Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.Exclude<ProjectM.Tiles.StaticTileModel>()
		    local58[2] = componentType13

		    Unity.Entities.ComponentType componentType14 = Unity.Entities.ComponentType.Exclude<ProjectM.DisabledWaitingForTransform>()
		    local58[3] = componentType14

		    Unity.Entities.ComponentType componentType15 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		    local58[4] = componentType15

		    Unity.Entities.ComponentType componentType16 = Unity.Entities.ComponentType.Exclude<ProjectM.Tiles.DisabledTileModel>()
		    local58[5] = componentType16

		    Unity.Entities.ComponentType componentType17 = Unity.Entities.ComponentType.Exclude<ProjectM.Network.DisabledDueToTimeout>()
		    local58[6] = componentType17
		    System.Int32 2 = 2

		    Unity.Entities.EntityQueryDesc entityQueryDesc2 = SystemUtilities.CreateEntityQueryDesc(2, local58) //(EntityQueryOptions options, ComponentType[] componentTypes)

		    if (entityQueryDesc2 != 0)

		        if (entityQueryDesc2 == 0)
                    goto INSN_1827A779A
                endif
		    endif
            
		endif
        
		local57[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._CalculateChangeQuery = constant101
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void OnUpdate()
		ulong local1 = 0

		Unity.Jobs.JobHandle dependency = .Dependency
		Unity.Jobs.JobHandle _ReaderHandle = this._ReaderHandle

		[instruction error - managed method being called is null]

		base.set_Dependency()
		ulong local9 = 0
		this._ReaderHandle = local9
		this._ReaderHandle.version = local9

		.Clear()
		ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager = this._DirtyTileBoundsManager

		Unity.Collections.NativeQueue`1<ProjectM.CustomDirtyTileBoundsEvent> dirtyBoundsMergeQueueAsync = .GetDirtyBoundsMergeQueueAsync()

		Unity.Jobs.JobHandle dependency2 = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.LocalToWorld> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Transforms.LocalToWorld>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.TileBounds>()

		Unity.Entities.World world = base.World

		System.Boolean isServerWorld = ProjectM.WorldUtility.IsServerWorld(world) //(World world)

		Unity.Jobs.JobHandle dependency3 = .Dependency
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.
		  = dependency3.

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.UpdateTilePositionSystem/CalculateManualChangesJob>()

		base.set_Dependency()

		System.UInt32 lastSystemVersion = base.LastSystemVersion

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.LocalToWorld> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.LocalToWorld>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.TileData>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.TilePosition>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.TileBounds>()
		throw new System.NullReferenceException()
		Unity.Entities.EntityQuery _CalculateChangeQuery = this._CalculateChangeQuery

		Unity.Jobs.JobHandle dependency4 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.UpdateTilePositionSystem/CalculateChangesJob>()

		base.set_Dependency()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Jobs.JobHandle dependency5 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Jobs.IJobExtensions.Schedule<ProjectM.UpdateTilePositionSystem/ProcessDelayedWriteTilePositionTasks>()

		base.set_Dependency()
		ProjectM.DirtyTileBoundsManager _DirtyTileBoundsManager2 = this._DirtyTileBoundsManager

		Unity.Jobs.JobHandle dependency6 = .Dependency

		_DirtyTileBoundsManager2.AddInputJobHandle()

		Unity.Jobs.JobHandle dependency7 = .Dependency
		this._WriterHandle = constant103
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UpdateTilePositionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


