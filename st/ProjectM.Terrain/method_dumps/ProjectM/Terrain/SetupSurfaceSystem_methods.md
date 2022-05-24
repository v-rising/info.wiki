Type: SetupSurfaceSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupSurfaceSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Terrain.TerrainChunkLoadedEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._NewTerrainQuery = constant12

		base.RequireForUpdate()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupSurfaceSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<ProjectM.Terrain.TerrainChunkLoadedEvent> nativeArray = .ToComponentDataArray<ProjectM.Terrain.TerrainChunkLoadedEvent>()

		while (local2 < )
		    System.Int32 0 = 0

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    Unity.Entities.Entity entity = .CreateEntity()

		    System.Boolean boolean = .AddComponentData<ProjectM.Terrain.RecalculateSurfaceColorsEvent>()

		    Unity.Entities.EntityManager entityManager3 = base.EntityManager

		    Unity.Entities.EntityManager entityManager4 = base.EntityManager

		    Unity.Entities.Entity entity2 = .CreateEntity()

		    System.Boolean boolean2 = .AddComponentData<ProjectM.Terrain.RecalculateSurfaceTypesEvent>()
		    local2 += 1
		endwhile
        
		throw new System.MissingMethodException()

		if (local22 != 0)
            goto INSN_18111031E
        endif
		return

		INSN_18111031E:



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupSurfaceSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.SetupSurfaceSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


