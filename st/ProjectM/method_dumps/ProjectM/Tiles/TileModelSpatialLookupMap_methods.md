Type: TileModelSpatialLookupMap


	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 4 = 4

		..ctor(0x186A0, 4) //(Int32 capacity, Allocator allocator)
		this._LookupMap = local1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local3 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		local3[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local3[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileModelSpatialData>()
		local3[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		local3[3] = componentType4

		Unity.Entities.EntityQueryDesc entityQueryDesc = ProjectM.TileModelQueryDesc.QueryEnabledTileModels(local3) //(ComponentType[] componentTypes)

		if (entityQueryDesc != 0)

		    if (entityQueryDesc == 0)
                goto INSN_184BC7B45
            endif
		endif
        
		local2[0] = entityQueryDesc

		[instruction error - managed method being called is null]
		ulong local11 = 0
		this._AddedQuery = constant39

		.SetSharedComponentFilter<ProjectM.TileModelRegistrationState>(local11) //(SharedComponent1 sharedComponent1)
		Unity.Entities.EntityQueryDesc[] local12 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local13 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		local13[0] = componentType5

		Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()
		local13[1] = componentType6

		Unity.Entities.ComponentType componentType7 = Unity.Entities.ComponentType.ReadWrite<ProjectM.TileModelSpatialData>()
		local13[2] = componentType7

		Unity.Entities.ComponentType componentType8 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		local13[3] = componentType8

		Unity.Entities.ComponentType componentType9 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local13[4] = componentType9

		Unity.Entities.EntityQueryDesc entityQueryDesc2 = ProjectM.TileModelQueryDesc.QueryEnabledTileModels(local13) //(ComponentType[] componentTypes)

		if (entityQueryDesc2 == 0)
            goto INSN_184BC79EF
        endif

		if (entityQueryDesc2 == 0)
            goto INSN_184BC7BB5
        endif

		INSN_184BC79EF:
		local12[0] = entityQueryDesc2

		[instruction error - managed method being called is null]
		this._UpdatedQuery = constant63

		Unity.Entities.ComponentType componentType10 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TilePosition>()

		.SetChangedVersionFilter(componentType10) //(ComponentType componentType)

		.AddSharedComponentFilter<ProjectM.TileModelRegistrationState>()
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType11 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileData>()
		local24[0] = componentType11

		Unity.Entities.ComponentType componentType12 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelSpatialData>()
		local24[1] = componentType12

		Unity.Entities.ComponentType componentType13 = Unity.Entities.ComponentType.ReadOnly<ProjectM.TileModelRegistrationState>()
		local24[2] = componentType13

		Unity.Entities.EntityQueryDesc[] entityQueryDescArray = ProjectM.TileModelQueryDesc.QueryDisabledTileModels(local24) //(ComponentType[] componentTypes)

		[instruction error - managed method being called is null]
		this._RemovedQuery = constant81

		.SetSharedComponentFilter<ProjectM.TileModelRegistrationState>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void OnUpdate()

		.Complete()
		ulong local3 = 0
		this._InputJobHandle = local3
		this._InputJobHandle.version = local3

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()
		System.Int32 local6 = entityTypeHandle.m_Length

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TilePosition> componentTypeHandle = .GetComponentTypeHandle<ProjectM.TilePosition>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileModelSpatialData> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.TileModelSpatialData>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileBounds> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.TileBounds>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileData> componentTypeHandle4 = .GetComponentTypeHandle<ProjectM.TileData>()

		Unity.Entities.EntityTypeHandle entityTypeHandle2 = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.TileModelSpatialData> componentTypeHandle5 = .GetComponentTypeHandle<ProjectM.TileModelSpatialData>()
		Unity.Entities.EntityQuery _RemovedQuery = this._RemovedQuery

		Unity.Jobs.JobHandle dependency = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Tiles.TileModelSpatialLookupMap/RemovedJob>()

		base.set_Dependency()

		Unity.Entities.EntityTypeHandle entityTypeHandle3 = base.GetEntityTypeHandle()
		Unity.Entities.EntityQuery _UpdatedQuery = this._UpdatedQuery

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle2 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Tiles.TileModelSpatialLookupMap/UpdatedJob>()

		base.set_Dependency()
		Unity.Entities.EntityQuery _AddedQuery = this._AddedQuery

		Unity.Jobs.JobHandle dependency3 = .Dependency

		Unity.Jobs.JobHandle jobHandle3 = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Tiles.TileModelSpatialLookupMap/AddedJob>()

		base.set_Dependency()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void AddInputJobHandle(Unity.Jobs.JobHandle inputDeps)
		Unity.Jobs.JobHandle _InputJobHandle = this._InputJobHandle

		[instruction error - managed method being called is null]
		this._InputJobHandle = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	ProjectM.Tiles.SpatialLookupParams GetLookupParamsAsync(Unity.Entities.ComponentSystemBase system, Unity.Jobs.JobHandle& lookupDeps)

		Unity.Jobs.JobHandle dependency = .Dependency
		il2cppMethodInfo. = constant6

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileBounds>()
		  = system.
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this. = m_Cache
		this.m_StatePtr = constant16
		this. = m_Cache2
		this._AddedQuery.__seqno = local6
		this._UpdatedQuery.__seqno = m_Cache
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	ProjectM.Tiles.SpatialLookupParams GetLookupParamsAndComplete(Unity.Entities.ComponentSystemBase system)
		ulong local2 = 0

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileBounds>()
		  = system.
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache
		this. = m_Cache
		this.m_StatePtr = constant17
		this. = m_Cache2
		this._AddedQuery.__seqno = local8
		this._UpdatedQuery.__seqno = m_Cache
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	Unity.Collections.NativeList`1<Unity.Entities.Entity> GetEntities(Unity.Entities.ComponentSystemBase system, ProjectM.BoundsMinMax bounds, ProjectM.TileType tileTypes, Unity.Collections.Allocator allocator)
		ulong local5 = 0

		..ctor()
		ulong local6 = 0

		Unity.Jobs.JobHandle dependency = .Dependency

		.Complete()

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.DestroyTag>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TileBounds>()
		  = system.
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity2.m_Cache
		ulong local15 = 0

		Unity.Jobs.IJobExtensions.Run<ProjectM.Tiles.TileModelSpatialLookupMap/GetEntitiesJob>()
		this. = local5
		return this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	static System.Void GetEntitiesAsJob(ProjectM.BoundsMinMax bounds, ProjectM.TileType tileTypes, ProjectM.Tiles.SpatialLookupParams lookupParams, Unity.Collections.NativeList`1<Unity.Entities.Entity> result)
		ulong local4 = 0
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileBounds> boundsType = lookupParams.BoundsType
		Unity.Entities.LookupCache m_Cache = lookupParams.BoundsType.m_Cache
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParams.DestroyType
		Unity.Entities.LookupCache m_Cache2 = lookupParams.DestroyType.m_Cache

		Unity.Jobs.IJobExtensions.Run<ProjectM.Tiles.TileModelSpatialLookupMap/GetEntitiesJob>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Tiles.TileModelSpatialLookupMap
	System.Void OnCreateForCompiler()

		base..ctor()
		return


