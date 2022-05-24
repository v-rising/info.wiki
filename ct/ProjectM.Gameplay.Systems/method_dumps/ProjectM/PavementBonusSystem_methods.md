Type: PavementBonusSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.PavementBonusSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem

		Unity.Entities.World world2 = base.World

		ProjectM.ModificationSystem existingSystem2 = world2.GetExistingSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = existingSystem2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[5]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.IsConnected>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PavementBonus>()
		local7[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Movement>()
		local7[3] = componentType4

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FloatModificationBuffer>()
		local7[4] = componentType5

		[instruction error - managed method being called is null]
		this._TargetQuery = constant32
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PavementBonusSystem
	System.Void OnUpdate()

		base.CompleteDependency()

		System.Int32 int32 = .CalculateChunkCount()
		System.Int64 local5 = 30

		.UpdateChunkRange(int32, local5, 0.5) //(Int32 chunkCountInQuery, Int32 frameRate, Single updateFrequency)

		Unity.Entities.EntityTypeHandle entityTypeHandle = base.GetEntityTypeHandle()

		Unity.Entities.ComponentTypeHandle`1<Unity.Transforms.Translation> componentTypeHandle = .GetComponentTypeHandle<Unity.Transforms.Translation>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.PavementBonus> componentTypeHandle2 = .GetComponentTypeHandle<ProjectM.PavementBonus>()

		Unity.Entities.ComponentTypeHandle`1<ProjectM.Movement> componentTypeHandle3 = .GetComponentTypeHandle<ProjectM.Movement>()

		Unity.Entities.BufferTypeHandle`1<ProjectM.FloatModificationBuffer> bufferTypeHandle = .GetBufferTypeHandle<ProjectM.FloatModificationBuffer>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TileData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PavementBonusSource> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.PavementBonusSource>()

		Unity.Entities.BufferFromEntity`1<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.CastleBuilding.CastleBuildingAttachToParentsBuffer>()
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem
		  = bufferFromEntity.

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)
		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.DestroyTag> destroyType = lookupParamsAndComplete.DestroyType
		System.Int32 _TotalChunkCount = this._ChunkRange._TotalChunkCount
		Unity.Entities.EntityQuery _TargetQuery = this._TargetQuery
		_TotalChunkCount. = _TargetQuery
		_TotalChunkCount. = destroyType
		_TotalChunkCount. = _TargetQuery
		_TotalChunkCount. = destroyType
		_TotalChunkCount. = _TargetQuery
		_TotalChunkCount. = destroyType
		_TotalChunkCount. = _TargetQuery
		_TotalChunkCount. = destroyType

		if (_TileModelSpatialLookupMap == 0)
		    _TotalChunkCount.m_value = _TargetQuery
		    _TotalChunkCount. = destroyType
		    _TotalChunkCount. = _TargetQuery
		    _TotalChunkCount. = destroyType
		    _TotalChunkCount. = _TargetQuery
		    _TotalChunkCount. = destroyType
		    _TotalChunkCount. = _TargetQuery

		    Unity.Entities.JobChunkExtensions.Run<ProjectM.PavementBonusSystem/UpdatePavementBonusJob>()
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PavementBonusSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PavementBonusSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


