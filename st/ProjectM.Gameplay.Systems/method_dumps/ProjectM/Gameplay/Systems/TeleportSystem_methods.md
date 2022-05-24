Type: TeleportSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	System.Void OnCreate()
		Unity.Entities.ComponentType[] local1 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.TeleportDebugEvent>()
		local1[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.FromCharacter>()
		local1[1] = componentType2

		[instruction error - managed method being called is null]
		this._Query = constant15

		Unity.Entities.World world = base.World

		ProjectM.Network.NetworkIdSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.Network.NetworkIdSystem>()
		this._NetworkIdSystem = orCreateSystem
		Unity.Entities.EntityQuery _Query = this._Query

		base.RequireForUpdate(_Query) //(EntityQuery query)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	System.Void OnUpdate()
		. = 18446744073709551614

		if (constant1 == 0)
		endif
        
		ulong local1 = 0
		ulong local2 = 0
		System.Int32 4 = 4
		System.Int32 3 = 3

		..ctor(4, 3) //(Int32 initialCapacity, Allocator allocator)
		ulong local3 = 0

		ProjectM.TeamChecker local4 = ProjectM.TeamChecker.Create()
		System.Int32 2 = 2
		System.Int32 local5 = local4._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	System.Void TeleportCharacter(ProjectM.TeamChecker teamChecker, Unity.Collections.NativeList`1<Unity.Entities.Entity> entities, ProjectM.Network.TeleportDebugEvent teleportData, ProjectM.Network.FromCharacter fromCharacter, Unity.Entities.Entity selfCharacterEntity, Unity.Transforms.Translation selfTranslation)
		ulong local8 = 0
		System.Int64 local9 = 496
		ulong local10 = 0
		ulong local11 = 0
		System.Int64 local12 = 344
		System.Byte local14 = teleportData.TargetNetworkId.Generation
		System.Int32 2 = 2
		System.Int32 local15 = teamChecker._GetUnitTeam.m_TypeIndex



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 2
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityCategory>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[1] = componentType2
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>TeleportJob_entityQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local13 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local13, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Gameplay.Systems.TeleportSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_TeleportJob.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local17 = 0
		ulong local18 = 0
		System.Int32 constant39 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("TeleportJob", {'constant39' (constant value of type System.UInt16)}, local17, local18) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>TeleportJob_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForTeleportJob_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[2]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityCategory>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant28
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.TeleportSystem
	static System.Void Initialize$<>c__DisplayClass_TeleportJob_RunWithoutJobSystem_0000167C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


