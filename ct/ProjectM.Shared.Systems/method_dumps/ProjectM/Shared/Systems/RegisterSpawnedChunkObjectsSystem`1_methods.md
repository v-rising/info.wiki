Type: RegisterSpawnedChunkObjectsSystem`1


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterSpawnedChunkObjectsSystem`1
	System.Void OnCreate()
		ulong local1 = 0

		Unity.Entities.World local2 = base.World

		ProjectM.Terrain.ChunkObjectManager local3 = local2.GetExistingSystem<ProjectM.Terrain.ChunkObjectManager>()
		this._ChunkPortalQuery = local3
		Unity.Entities.EntityQueryDesc[] local4 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType local6 = Unity.Entities.ComponentType.ReadOnly()
		local5[0] = local6

		Unity.Entities.ComponentType local7 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ChunkPortal>()
		local5[1] = local7

		Unity.Entities.ComponentType local8 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local5[2] = local8

		Unity.Entities.ComponentType local9 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		ulong local10 = 0
		local5[3] = local9
		System.Int32 2 = 2

		Unity.Entities.EntityQueryDesc local11 = SystemUtilities.CreateEntityQueryDesc(2, local5) //(EntityQueryOptions options, ComponentType[] componentTypes)

		if (local11 != 0)

		    if (local11 == 0)
                goto INSN_181C5CA95
            endif
		endif
        
		local4[0] = local11
		ulong local12 = 0

		[instruction error - managed method being called is null]



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterSpawnedChunkObjectsSystem`1
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Int64 local3 = 512
		ulong local4 = 0
		ulong local5 = 0
		Unity.Entities.EntityQuery local6 = this._ChunkPortalQuery
		ulong local7 = 0

		local6.Complete()
		Unity.Entities.EntityQuery local8 = this._ChunkPortalQuery
		ulong local9 = 0
		local8. = local9
		local8. = local9
		Unity.Entities.EntityQuery local10 = this._ChunkPortalQuery
		ulong local11 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,ProjectM.Terrain.ChunkWaypointData> local12 = .GetChunkWaypointsAsync()
		ulong local14 = 0

		.Complete()
		Unity.Entities.EntityQuery local15 = this._ChunkPortalQuery
		ulong local16 = 0

		Unity.Collections.NativeList`1<ProjectM.Terrain.NetherSpawnPositionData> local17 = .GetNetherSpawnPositionsAsync()
		ulong local19 = 0

		.Complete()
		Unity.Entities.EntityQuery local20 = this._ChunkPortalQuery
		ulong local21 = 0

		Unity.Collections.NativeHashMap`2<ProjectM.Terrain.TerrainChunk,Unity.Collections.FixedList512`1<ProjectM.Terrain.ChunkPortalData>> local22 = .GetChunkPortalsAsync()
		ulong local24 = 0

		.Complete()
		ulong local25 = 0



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterSpawnedChunkObjectsSystem`1
	System.Void .ctor()

		base..ctor()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.RegisterSpawnedChunkObjectsSystem`1
	System.Void OnCreateForCompiler()

		base..ctor()
		return
		throw new System.NullReferenceException()


