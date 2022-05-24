Type: DestroySpawnChainChildrenOnDestroySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.DestroyBarrier existingSystem = world.GetExistingSystem<ProjectM.DestroyBarrier>()
		this._DestroyBarrier = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void OnUpdate()

		this.DestroyChildsOnChainDestroy()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void DestroyChildsOnChainDestroy()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SpawnChain_DestroyChildsOnDestroy_entityQuery = this.<>SpawnChain_DestroyChildsOnDestroy_entityQuery
		Unity.Profiling.ProfilerMarker <>SpawnChain_DestroyChildsOnDestroy_profilerMarker = this.<>SpawnChain_DestroyChildsOnDestroy_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>SpawnChain_DestroyChildsOnDestroy_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void <DestroyChildsOnChainDestroy>b__3_0(Unity.Entities.Entity spawnChain, ProjectM.SpawnChainData/ActiveChildElement& activeElement)

		Unity.Entities.EntityManager entityManager = base.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.DestroyState>(spawnChain) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = base.EntityManager

		    ProjectM.DestroyState componentData = .GetComponentData<ProjectM.DestroyState>(spawnChain) //(Entity entity)

		    if (componentData != 0)
                goto INSN_1849CB1F8
            endif
		endif
        

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.PlacementDestroyData>(spawnChain) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1849CB139
        endif

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		ProjectM.PlacementDestroyData componentData2 = .GetComponentData<ProjectM.PlacementDestroyData>(spawnChain) //(Entity entity)
		ProjectM.CastleBuilding.Placement.TileModelDestroyReason local17 = componentData2.DestroyReason

		..ctor(local17) //(T value)

		INSN_1849CB139:

		Unity.Entities.EntityManager entityManager5 = base.EntityManager
		Unity.Entities.Entity activeEntity = activeElement.ActiveEntity

		System.Boolean boolean3 = .Exists(activeEntity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1849CB1E7
        endif

		Unity.Entities.EntityManager entityManager6 = base.EntityManager
		Unity.Entities.Entity activeEntity2 = activeElement.ActiveEntity
		ulong local27 = 0

		ProjectM.Shared.DestroyUtility.Destroy(entityManager6, activeEntity2, local27) //(EntityManager entityManager, Entity entity, DestroyDebugReason debugReason)

		if ( == 0)
            goto INSN_1849CB1E7
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager
		Unity.Entities.Entity activeEntity3 = activeElement.ActiveEntity

		System.Boolean boolean4 = .HasComponent<ProjectM.PlacementDestroyData>(activeEntity3) //(Entity entity)

		if (boolean4 == False)
            goto INSN_1849CB1E7
        endif

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		ProjectM.PlacementDestroyData value = .Value
		ProjectM.CastleBuilding.Placement.TileModelDestroyReason local36 = value.DestroyReason

		.SetComponentData<ProjectM.PlacementDestroyData>()

		INSN_1849CB1E7:
		ulong local37 = 0

		[instruction error - managed method being called is null]
		activeElement.ActiveEntity = value

		INSN_1849CB1F8:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnChainData/ActiveChildElement>()
		local5[1] = componentType2
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>SpawnChain_DestroyChildsOnDestroy_entityQuery = constant28

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SpawnChain_DestroyChildsOnDestroy", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SpawnChain_DestroyChildsOnDestroy_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DestroySpawnChainChildrenOnDestroySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSpawnChain_DestroyChildsOnDestroy_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.DestroyTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SpawnChainData/ActiveChildElement>()
		local4[1] = componentType2
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 27

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


