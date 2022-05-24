Type: TerrainChunkAuthoringSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkAuthoringSystem
	System.Void OnCreate()

		base.OnCreate()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkAuthoringSystem
	System.Void OnUpdate()

		Unity.Entities.EntityQueryBuilder entities = .Entities
		System.Int32 112 = 112
		  = entities.
		  = entities.
		  = entities.
		  = entities.

		..ctor(this, {'<OnUpdate>b__1_0' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)

		.ForEach<ProjectM.Terrain.TerrainChunkAuthoring>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkAuthoringSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkAuthoringSystem
	System.Void <OnUpdate>b__1_0(ProjectM.Terrain.TerrainChunkAuthoring parentChunk)
		ulong local2 = 0

		Unity.Entities.Entity primaryEntity = base.GetPrimaryEntity(parentChunk) //(Component component)

		[instruction error - managed method being called is null]

		ProjectM.Terrain.ChunkConversionOffsetAuthoring component = parentChunk.GetComponent<ProjectM.Terrain.ChunkConversionOffsetAuthoring>()
		ulong local10 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(component, local10) //(Object x, Object y)

		if (boolean != False)
		    ProjectM.Terrain.TerrainChunk coordinate = component.Coordinate
		endif
        

		System.UInt64 uInt64 = Unity.Collections.xxHash3.Read64LE(local2) //(Void* addr)

		Unity.Entities.EntityManager dstEntityManager = base.DstEntityManager

		System.Boolean boolean2 = .AddComponentData<ProjectM.Terrain.ParentTerrain>()

		Unity.Entities.EntityManager dstEntityManager2 = base.DstEntityManager

		System.Boolean boolean3 = .AddComponentData<ProjectM.Terrain.TerrainChunk>(primaryEntity, local2) //(Entity entity, T componentData)

		Unity.Entities.EntityManager dstEntityManager3 = base.DstEntityManager

		System.Boolean boolean4 = .AddSharedComponentData<ProjectM.Terrain.TerrainChunkShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.TerrainChunkAuthoringSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


