Type: GarbageCollectArchetypeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.GarbageCollectArchetypeSystem
	System.Void OnCreate()
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()
		this._Stopwatch = stopwatch

		Unity.Entities.EntityManager entityManager = base.EntityManager

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'SceneTag' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.op_Implicit(typeFromHandle) //(Type type)
		local7[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()

		Unity.Entities.EntityQueryMask entityQueryMask = .GetEntityQueryMask()
		this._SceneTagMask = constant26

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.EntityManager entityManager4 = base.EntityManager
		Unity.Entities.ComponentType[] local21 = new Unity.Entities.ComponentType[1]

		System.Type typeFromHandle2 = System.Type.GetTypeFromHandle({'Prefab' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.op_Implicit(typeFromHandle2) //(Type type)
		local21[0] = componentType2

		Unity.Entities.EntityQuery entityQuery2 = .CreateEntityQuery()

		Unity.Entities.EntityQueryMask entityQueryMask2 = .GetEntityQueryMask()
		this._PrefabMask = constant40
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.GarbageCollectArchetypeSystem
	System.Void OnUpdate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.CompleteAllJobs()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		.GarbageCollectArchetypes()

		Unity.Entities.EntityManager entityManager3 = base.EntityManager
		Unity.Entities.EntityQueryMask _PrefabMask = this._PrefabMask
		Unity.Entities.EntityQueryMask _SceneTagMask = this._SceneTagMask

		.PerformChunkDefragmentation()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GarbageCollectArchetypeSystem
	System.Void PerformChunkDefragmentationAll(System.Boolean logResult)
		ulong local2 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		.CompleteAllJobs()

		Unity.Entities.EntityManager entityManager2 = base.EntityManager
		System.Diagnostics.Stopwatch stopwatch = new System.Diagnostics.Stopwatch()

		stopwatch..ctor()
		Unity.Entities.EntityQueryMask _PrefabMask = this._PrefabMask
		Unity.Entities.EntityQueryMask _SceneTagMask = this._SceneTagMask

		.PerformChunkDefragmentation()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GarbageCollectArchetypeSystem
	System.Void .ctor()

		this.OnCreateForCompiler()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GarbageCollectArchetypeSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		return


