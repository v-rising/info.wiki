Type: BeginFluffConversionSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	static System.Void AddTerrainChunkBindng(GameObjectConversionSystem conversionSystem, ProjectM.Terrain.SurfaceFluffParentAuthoring fluffParent, Unity.Entities.Entity targetEntity)
		ulong local3 = 0

		Unity.Entities.Entity primaryEntity = conversionSystem.GetPrimaryEntity(fluffParent) //(Component component)

		ProjectM.Terrain.TerrainChunk coordinate = fluffParent.GetCoordinate()

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager dstEntityManager = conversionSystem.DstEntityManager

		System.Boolean boolean = .AddComponentData<ProjectM.Terrain.ParentTerrain>()

		Unity.Entities.EntityManager dstEntityManager2 = conversionSystem.DstEntityManager

		System.Boolean boolean2 = .AddComponentData<ProjectM.Terrain.TerrainChunk>(targetEntity, coordinate) //(Entity entity, T componentData)

		Unity.Entities.EntityManager dstEntityManager3 = conversionSystem.DstEntityManager

		System.Boolean boolean3 = .AddSharedComponentData<ProjectM.Terrain.TerrainChunkShared>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	System.Void OnCreate()

		base.OnCreate()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	System.Void ClearFluffContexts()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> fluffConversionContexts = this.FluffConversionContexts

		System.Collections.Generic.List`1/Enumerator<T> enumerator = .GetEnumerator()

		System.Boolean boolean = .MoveNext()

		if (boolean != False)
		    System.Int32 40 = 40
		    throw new System.MissingMethodException()
		endif
        

		.Dispose()

		if (local8 != 0)
            goto INSN_1832D2D08
        endif

		.Clear()
		return
		throw new System.NullReferenceException()
		throw new System.NullReferenceException()

		INSN_1832D2D08:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	static System.Void DeclareReferencedPrefabs(ProjectM.Terrain.SurfaceFluffParentAuthoring fluffParent, System.Collections.Generic.List`1<UnityEngine.GameObject> referencedPrefabs)



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	System.Void OnUpdate()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	System.Void .ctor()
		System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext> list = new System.Collections.Generic.List`1<ProjectM.Terrain.FluffConversionContext>()

		list..ctor()
		this.FluffConversionContexts = list

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.BeginFluffConversionSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


