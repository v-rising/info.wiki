Type: FadeOutUpperRoomPartsSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void OnCreate()
		ulong local2 = 0

		..ctor(4, 4) //(Int32 capacity, Allocator allocator)
		this._CheckedEntities = local2

		Unity.Entities.World world = base.World

		ProjectM.Tiles.TileModelSpatialLookupMap existingSystem = world.GetExistingSystem<ProjectM.Tiles.TileModelSpatialLookupMap>()
		this._TileModelSpatialLookupMap = existingSystem
		ulong local7 = 0

		System.Int32 int = UnityEngine.PlayerPrefs.GetInt("fadeoutmode", local7) //(String key, Int32 defaultValue)
		this._FadeOutMode = int
		. = 0
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void SetFadeOutMode(ProjectM.Presentation.FadeOutModeEnum mode)
		this._FadeOutMode = mode
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void OnUpdate()

		if (this._FadeOutMode != 2)
		    ProjectM.Tiles.TileModelSpatialLookupMap _TileModelSpatialLookupMap = this._TileModelSpatialLookupMap

		    ProjectM.Tiles.SpatialLookupParams lookupParamsAndComplete = .GetLookupParamsAndComplete(_TileModelSpatialLookupMap) //(ComponentSystemBase system)

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Presentation.CanFadeOut>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloor> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloor>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleFloorRoof> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleFloorRoof>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoofOrnaments> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoofOrnaments>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoom> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoom>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TilePosition> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.TilePosition>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.TileData> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.TileData>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CastleBuilding.CastleRoomConnection> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.CastleBuilding.CastleRoomConnection>()

		    Unity.Entities.ComponentDataFromEntity`1<ProjectM.CanFly> componentDataFromEntity9 = .GetComponentDataFromEntity<ProjectM.CanFly>()

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    Unity.Jobs.JobHandle dependency = .Dependency

		    .ScheduleTimeInitialize()
		    Unity.Entities.EntityQuery <>FadeOutUpperRoomParts_entityQuery = this.<>FadeOutUpperRoomParts_entityQuery
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.
		      = dependency.

		    if (_TileModelSpatialLookupMap == 0)

		        Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.Presentation.FadeOutUpperRoomPartsSystem/ProjectM.Presentation.<>c__DisplayClass_FadeOutUpperRoomParts>()

		        base.set_Dependency()
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	static System.Void SetFadeout(ProjectM.NetworkedEntity networkedEntity, Unity.Entities.ComponentDataFromEntity`1<ProjectM.Presentation.CanFadeOut> getCanFadeOut)

		System.Boolean boolean = networkedEntity.TryGetSyncedEntity()

		if (boolean != False)

		    System.Boolean boolean2 = getCanFadeOut.HasComponent()

		    if (boolean2 != False)

		        ProjectM.Presentation.CanFadeOut item = getCanFadeOut.Item
		        ulong local7 = 0

		        getCanFadeOut.set_Item()
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>FadeOutUpperRoomParts_entityQuery = constant27
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Presentation.FadeOutUpperRoomPartsSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForFadeOutUpperRoomParts_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.LocalControlled>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


