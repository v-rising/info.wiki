Type: DestroyOnSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnSpawnSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DestroyOnSpawn>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local1[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<Unity.Entities.SpawnTag>()
		local1[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.Exclude<Unity.Entities.DestroyTag>()
		local1[3] = componentType4

		[instruction error - managed method being called is null]
		this._EntityQuery = constant21
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnSpawnSystem
	System.Void OnUpdate()
		ulong local2 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.Shared.DestroyUtility.Destroy()
		throw new System.MissingMethodException()

		if (constant9 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnSpawnSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.DestroyOnSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


