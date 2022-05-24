Type: SurfaceTypeUpdateSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTypeUpdateSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Terrain.TerrainManager existingSystem = world.GetExistingSystem<ProjectM.Terrain.TerrainManager>()
		this._TerrainManager = existingSystem
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.RecalculateSurfaceTypesEvent>()
		local4[0] = componentType

		[instruction error - managed method being called is null]
		this._EventQuery = constant16

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTypeUpdateSystem
	System.Void OnUpdate()
		ulong local1 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Terrain.RecalculateSurfaceTypesEvent> nativeArray = .ToComponentDataArray<ProjectM.Terrain.RecalculateSurfaceTypesEvent>()

		Unity.Entities.EntityManager entityManager = base.EntityManager
		Unity.Entities.EntityQuery _EventQuery = this._EventQuery

		this.DestroyEntity(_EventQuery) //(EntityQuery entityQuery)
		ProjectM.Terrain.TerrainManager _TerrainManager = this._TerrainManager

		ProjectM.Terrain.TerrainChunkLookup chunksAsync = .GetChunksAsync()

		Unity.Jobs.JobHandle dependency = .Dependency

		[instruction error - managed method being called is null]

		base.set_Dependency()

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceControlColors> bufferFromEntity = .GetBufferFromEntity<ProjectM.Terrain.SurfaceControlColors>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceControlIndexes> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.Terrain.SurfaceControlIndexes>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.Terrain.SurfaceTypeElement> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.Terrain.SurfaceTypeElement>()
		  = bufferFromEntity3.

		Unity.Jobs.JobHandle dependency2 = .Dependency

		Unity.Jobs.JobHandle jobHandle = Unity.Jobs.IJobExtensions.Schedule<ProjectM.Terrain.SurfaceTypeUpdateSystem/UpdateSurfaceTypesJob>()

		base.set_Dependency()
		ProjectM.Terrain.TerrainManager _TerrainManager2 = this._TerrainManager

		Unity.Jobs.JobHandle dependency3 = .Dependency

		_TerrainManager2.AddInputJobHandle()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTypeUpdateSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SurfaceTypeUpdateSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


