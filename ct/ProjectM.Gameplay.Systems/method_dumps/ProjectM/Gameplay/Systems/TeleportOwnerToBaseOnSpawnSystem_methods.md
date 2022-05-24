Type: TeleportOwnerToBaseOnSpawnSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.TeleportOwnerToBaseOnSpawn>()
		local1[0] = componentType

		[instruction error - managed method being called is null]
		this._TeleportOwnerComponentQuery = constant15

		base.RequireForUpdate()
		Unity.Entities.ComponentType[] local6 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RespawnPoint>()
		local6[0] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Team>()
		local6[1] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local6[2] = componentType4

		[instruction error - managed method being called is null]
		this._RespawnPointQuery = constant28
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	System.Void OnUpdate()
		ulong local2 = 0
		ulong local3 = 0
		System.Int64 local4 = 400
		ulong local5 = 0
		ulong local6 = 0
		System.Int64 local7 = 336
		ulong local8 = 0
		System.Int32 3 = 3

		Unity.Collections.NativeArray`1<Unity.Entities.Entity> local9 = .ToEntityArray()
		ulong local11 = 0

		Unity.Entities.ComponentDataFromEntity`1<Unity.Transforms.Translation> local12 = .GetComponentDataFromEntity<Unity.Transforms.Translation>()
		Unity.Entities.LookupCache local14 = local12.m_Cache
		ulong local15 = 0

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.LastTranslation> local16 = .GetComponentDataFromEntity<ProjectM.LastTranslation>()
		Unity.Entities.LookupCache local18 = local16.m_Cache
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local19 = 0

		ProjectM.TeamChecker local20 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local21 = local20._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityOwner>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>Teleport_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_Teleport.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("Teleport", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>Teleport_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTeleport_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.EntityOwner>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportOwnerToBaseOnSpawnSystem
	static System.Void Initialize$<>c__DisplayClass_Teleport_RunWithoutJobSystem_0000166B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


