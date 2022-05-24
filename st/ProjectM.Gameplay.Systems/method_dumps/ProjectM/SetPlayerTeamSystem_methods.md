Type: SetPlayerTeamSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SetPlayerTeamDebugEvent>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._Query = constant13

		base.RequireForUpdate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	System.Void OnUpdate()
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity playerTeamPrefab = _PrefabCollectionSystem.PlayerTeamPrefab

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		[instruction error - managed method being called is null]

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>SetPlayerTeamJob2_entityQuery = this.<>SetPlayerTeamJob2_entityQuery
		Unity.Profiling.ProfilerMarker <>SetPlayerTeamJob2_profilerMarker = this.<>SetPlayerTeamJob2_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute(this, <>SetPlayerTeamJob2_entityQuery) //(ComponentSystemBase componentSystem, EntityQuery query)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant7 == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity(<>SetPlayerTeamJob2_entityQuery) //(EntityQuery entityQuery)
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	ProjectM.Team SetNewTeam(ProjectM.Network.FromCharacter character, Unity.Entities.Entity newTeamEntity)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = character.EntityManager

		ProjectM.UserTeam componentData = character.GetComponentData<ProjectM.UserTeam>(local4) //(Entity entity)

		[instruction error - managed method being called is null]
		  = componentData.

		Unity.Entities.EntityManager entityManager2 = character.EntityManager

		character.SetComponentData<ProjectM.UserTeam>()

		character..ctor()
		ulong local12 = 0

		Unity.Entities.EntityManager entityManager3 = character.EntityManager

		ProjectM.Team componentData2 = character.GetComponentData<ProjectM.Team>(local12) //(Entity entity)
		ulong local15 = 0
		  = componentData2.

		Unity.Entities.EntityManager entityManager4 = character.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> buffer = character.GetBuffer<ProjectM.NetworkedEntityModificationBuffer>(local15) //(Entity entity)

		character.Set()

		Unity.Entities.EntityManager entityManager5 = character.EntityManager

		character.SetComponentData<ProjectM.Team>()
		ulong local21 = 0

		Unity.Entities.EntityManager entityManager6 = character.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.NetworkedEntityModificationBuffer> buffer2 = character.GetBuffer<ProjectM.NetworkedEntityModificationBuffer>(local21) //(Entity entity)

		character.Set()

		Unity.Entities.EntityManager entityManager7 = character.EntityManager

		character.SetComponentData<ProjectM.Team>()
		this. = constant29
		this._Query = entityManager7
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	ProjectM.Team CreateNewTeam(ProjectM.Network.FromCharacter character, Unity.Entities.Entity playerTeamPrefab)

		Unity.Entities.EntityManager entityManager = character.EntityManager

		Unity.Entities.Entity entity = .Instantiate()

		ProjectM.Team team = .SetNewTeam()
		  = team.
		this. = constant6
		this._Query = team
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	System.Boolean TryFindTeam(System.Int32 teamId, Unity.Entities.Entity& teamEntity)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		System.Int32 1 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[0]

		System.Type typeFromHandle = System.Type.GetTypeFromHandle({'UserTeam' (constant value of type Mono.Cecil.TypeReference)}) //(RuntimeTypeHandle handle)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly(typeFromHandle) //(Type type)
		local7[0] = componentType

		Unity.Entities.EntityQuery entityQuery = .CreateEntityQuery()
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> nativeArray = .ToEntityArray()

		if (constant19 > 0)

		    if ("{il2cpp array field local17->}" != teamId)
		        local4 += 1
		    endwhile
            
		    goto INSN_180D18D82
            
		    ulong local18 = 0
		    teamEntity.Index = local18
		    ulong local19 = 0
		    throw new System.MissingMethodException()

		    .Dispose()

		    if (constant26 != 0)
                goto INSN_180D18DC7
            endif
		else
		    teamEntity.Index = local17
		    System.Int64 local22 = 1
		endif
        
		return local22
		throw new System.NullReferenceException()

		INSN_180D18DC7:



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SetPlayerTeamDebugEvent>()
		local5[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local5[1] = componentType2
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		ulong local9 = 0
		ulong local10 = 0
		System.Int32 constant29 = 1
		this.<>SetPlayerTeamJob2_entityQuery = constant28

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("SetPlayerTeamJob2", {'constant29' (constant value of type System.UInt16)}, local9, local10) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>SetPlayerTeamJob2_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetPlayerTeamSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForSetPlayerTeamJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.SetPlayerTeamDebugEvent>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()


