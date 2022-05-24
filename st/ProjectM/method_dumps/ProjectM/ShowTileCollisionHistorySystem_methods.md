Type: ShowTileCollisionHistorySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	System.Void OnCreate()

		Unity.Entities.EntityManager entityManager = base.EntityManager

		SingletonAccessor`1<T> singletonAccessor = SingletonAccessor`1.Create()
		this._WorldFrame = constant12
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowTileCollisionHistory>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.Exclude<ProjectM.ShowTileCollisionHistorySystem/ShowTileCollisionHistoryActive>()
		local4[1] = componentType2

		[instruction error - managed method being called is null]
		this._NewPreviewQuery = constant21
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.Exclude<ProjectM.ShowTileCollisionHistory>()
		local8[0] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ShowTileCollisionHistorySystem/ShowTileCollisionHistoryActive>()
		local8[1] = componentType4

		[instruction error - managed method being called is null]
		this._CleanupPreviewQuery = constant30
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int32 104 = 104
		ulong local5 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		while (local2 < )

		    Unity.Entities.EntityManager entityManager = base.EntityManager

		    Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowTileCollisionHistorySystem/ShowTileCollisionHistoryActive>()

		    Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()
		    ulong local14 = 0

		    ..ctor(componentType, componentType2, componentType3) //(ComponentType a, ComponentType b, ComponentType c)

		    .AddComponents()
		    local2 += 1
		endwhile
        
		local2 += 1
		ulong local17 = 0
		throw new System.MissingMethodException()

		if (local2 != 0)
            goto INSN_1847DD4BF
        endif

		if (local2 == 0)
            goto INSN_1847DD1B8
        endif
		System.Int32 -1 = 4294967295

		INSN_1847DD1B8:
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray2 = .ToEntityArray()

		while (local17 < )

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGrid>()

		    Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DrawGridBuffer>()

		    Unity.Entities.ComponentType componentType6 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowTileCollisionHistorySystem/ShowTileCollisionHistoryActive>()
		    ulong local27 = 0

		    ..ctor(componentType4, componentType5, componentType6) //(ComponentType a, ComponentType b, ComponentType c)

		    .RemoveComponent()
		    local17 += 1
		endwhile
        
		ulong local30 = 0
		throw new System.MissingMethodException()

		if (local2 != 0)
            goto INSN_1847DD4CA
        endif

		Unity.Entities.BufferFromEntity`1<ProjectM.DrawGridBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.DrawGridBuffer>()
		  = bufferFromEntity.

		ProjectM.WorldFrame singleton = .GetSingleton()

		[instruction error - managed method being called is null]

		Unity.Jobs.JobHandle dependency = .Dependency
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		Unity.Jobs.JobHandle jobHandle = Unity.Entities.JobChunkExtensions.ScheduleSingle<ProjectM.ShowTileCollisionHistorySystem/ProjectM.<>c__DisplayClass_ShowTileCollisionHistory>()

		.set_Dependency()
		return

		INSN_1847DD4BF:

		INSN_1847DD4CA:



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.ShowTileCollisionHistorySystem.<>GetEntityQuery_ForShowTileCollisionHistory_From()
		this.<>ShowTileCollisionHistory_entityQuery = constant2
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowTileCollisionHistorySystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForShowTileCollisionHistory_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ShowTileCollisionHistory>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileCollisionHistoryElement>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Network.TileCollisionHistoryMetadataElement>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DrawGrid>()
		local4[3] = componentType4
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant34
		return componentSystem
		throw new System.NullReferenceException()


