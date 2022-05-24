Type: RespawnPointSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointSpawnSystem
	System.Void OnUpdate()
		. = 18446744073709551614

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>OnUpdate_LambdaJob0_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant5 == 0)
		    return
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointSpawnSystem
	System.Void <OnUpdate>b__0_0(Unity.Entities.Entity entity, ProjectM.UserOwner& userOwner)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager

		ProjectM.RespawnPoint componentData = this.GetComponentData<ProjectM.RespawnPoint>(local5) //(Entity entity)
		System.Int32 version = componentData.RespawnPointOwner._Entity.Version
		ProjectM.PrefabGUID spawnSleepingBuff = componentData.SpawnSleepingBuff

		if (spawnSleepingBuff != 1)
		    ProjectM.PrefabGUID spawnSleepingBuff2 = componentData.SpawnSleepingBuff

		    if (spawnSleepingBuff2 != 2)
                goto INSN_1825C6B52
            endif
		endif
        
		ulong local14 = 0
		  = userOwner.

		Unity.Entities.EntityManager entityManager2 = base.EntityManager

		System.Boolean boolean = this.HasComponent<ProjectM.RespawnPointOwnerBuffer>(local14) //(Entity entity)

		if (boolean == False)
            goto INSN_1825C6B4A
        endif
		ulong local17 = 0

		Unity.Entities.EntityManager entityManager3 = base.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.RespawnPointOwnerBuffer> buffer = this.GetBuffer<ProjectM.RespawnPointOwnerBuffer>(local17) //(Entity entity)

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_1825C69A9
        endif

		T item = .Item
		  = .

		Unity.Entities.EntityManager entityManager4 = base.EntityManager

		System.Boolean boolean2 = this.HasComponent<ProjectM.RespawnPoint>()

		if (boolean2 == False)
            goto INSN_1825C6988
        endif
		ulong local27 = 0

		Unity.Entities.EntityManager entityManager5 = base.EntityManager

		ProjectM.RespawnPoint componentData2 = this.GetComponentData<ProjectM.RespawnPoint>(local27) //(Entity entity)

		if (constant32 != 1)
            goto INSN_1825C6964
        endif
		ProjectM.PrefabGUID spawnSleepingBuff3 = componentData2.SpawnSleepingBuff

		if (spawnSleepingBuff3 == constant32)
            goto INSN_1825C6B3A
        endif

		INSN_1825C6964:

		if (constant32 != 2)
            goto INSN_1825C6988
        endif
		ProjectM.PrefabGUID spawnSleepingBuff4 = componentData2.SpawnSleepingBuff

		if (spawnSleepingBuff4 == constant32)
            goto INSN_1825C6B3A
        endif

		INSN_1825C6988:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_1825C69A9:

		Unity.Entities.EntityManager entityManager6 = base.EntityManager

		System.Boolean boolean3 = this.HasComponent<ProjectM.Network.NetworkId>(entity) //(Entity entity)

		if (boolean3 == False)
            goto INSN_1825C69F2
        endif

		Unity.Entities.EntityManager entityManager7 = base.EntityManager

		ProjectM.Network.NetworkId componentData3 = this.GetComponentData<ProjectM.Network.NetworkId>(entity) //(Entity entity)

		INSN_1825C69F2:

		[instruction error - managed method being called is null]
		  = componentData3.

		System.Int32 int32 = .Add(entity) //(T elem)

		base.SetComponent<ProjectM.RespawnPoint>()

		if ( != 1)
            goto INSN_1825C6B3A
        endif

		Unity.Entities.EntityManager entityManager8 = base.EntityManager

		Unity.Entities.Entity entity = this.CreateEntity()

		Unity.Entities.EntityManager entityManager9 = base.EntityManager

		ProjectM.PrefabGUID componentData4 = this.GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager10 = base.EntityManager

		System.Boolean boolean4 = this.AddComponentData<ProjectM.ProgressAchievementEventV2>()

		INSN_1825C6B3A:

		INSN_1825C6B4A:

		INSN_1825C6B52:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPoint>()
		local5[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local5[2] = componentType3
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant32 = 1
		this.<>OnUpdate_LambdaJob0_entityQuery = constant31

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant32' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RespawnPointSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPoint>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.UserOwner>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()


