Type: CastleAnnouncementSystem_Client


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PrefabCollectionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionSystem>()
		this._PrefabCollectionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	System.Void OnUpdate()
		ulong local8 = 0

		Unity.Entities.EntityManager entityManager = base.EntityManager
		ProjectM.PrefabCollectionSystem _PrefabCollectionSystem = this._PrefabCollectionSystem

		Unity.Entities.Entity clanSystemSettings = _PrefabCollectionSystem.ClanSystemSettings

		ProjectM.Gameplay.Clan.ClanSystemSettingsComponent componentData = .GetComponentData<ProjectM.Gameplay.Clan.ClanSystemSettingsComponent>()
		System.Int32 4 = 4

		if (_PrefabCollectionSystem == 0)
		    ulong local24 = 0
		    System.Int32 3 = 3

		    ..ctor(3) //(Allocator label)

		    Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		    .ScheduleTimeInitialize(this, local24) //(CastleAnnouncementSystem_Client componentSystem, <>c__DisplayClass5_0& displayClass)

		    base.CompleteDependency()
		    Unity.Entities.EntityQuery <>HandleCastleBreachedEvent_entityQuery = this.<>HandleCastleBreachedEvent_entityQuery
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent.s_RunWithoutJobSystemDelegateFieldNoBurst
		    Unity.Profiling.ProfilerMarker <>HandleCastleBreachedEvent_profilerMarker = this.<>HandleCastleBreachedEvent_profilerMarker

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent>()
		    System.Int64 local37 = 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant33 != 0)
                goto INSN_181DFFA77
            endif

		    if (local37 == 0)
                goto INSN_181DFF77F
            endif
		    System.UInt32 local39 = local37 - 1

		    INSN_181DFF77F:

		    .WriteToDisplayClass(local24) //(<>c__DisplayClass5_0& displayClass)

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent>()
		    local39 += 1

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant48 != 0)
                goto INSN_181DFFA82
            endif

		    if (local39 == 0)
                goto INSN_181DFF86C
            endif
		    System.UInt32 local50 = local39 - 1
		    local39 = local50
		    if ( == 359) local39 = local50

		    INSN_181DFF86C:

		    .WriteToDisplayClass(local24) //(<>c__DisplayClass5_0& displayClass)

		    [instruction error - managed method being called is null]

		    .ScheduleTimeInitialize()

		    .CompleteDependency()
		    Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent.s_RunWithoutJobSystemDelegateFieldNoBurst

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		    Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent>()

		    Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		    if (constant63 != 0)
                goto INSN_181DFFA8D
            endif

		    .WriteToDisplayClass(local24) //(<>c__DisplayClass5_0& displayClass)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    [instruction error - managed method being called is null]

		    .Dispose()

		    if ( != 0)
                goto INSN_181DFF9AC
            endif

		    if ( != 0)
                goto INSN_181DFF9A2
            endif

		    if ( == 0)
                goto INSN_181DFF9C5
            endif

		    INSN_181DFF9A2:

		    INSN_181DFF9AC:

		    ProjectM.Audio.UIAudio.Play()

		    INSN_181DFF9C5:

		    Unity.Entities.EntityManager entityManager3 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager4 = .EntityManager

		    .DestroyEntity()

		    Unity.Entities.EntityManager entityManager5 = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()

		    INSN_181DFFA77:

		    INSN_181DFFA82:

		    INSN_181DFFA8D:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.CastleWallBreachedEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>HandleCastleBreachedEvent_entityQuery = constant34
		this._EventQueryBreach = constant35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleBreachedEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant41 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleCastleBreachedEvent", {'constant41' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleCastleBreachedEvent_profilerMarker = intPtr
		Unity.Entities.EntityQueryDesc[] local14 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local14[0] = entityQueryDesc2
		Unity.Entities.ComponentType[] local17 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NewSiegeWeapon>()
		local17[0] = componentType2
		entityQueryDesc2.All = local17

		[instruction error - managed method being called is null]
		this.<>HandleSiegeMakingEvent_entityQuery = constant62
		this._EventQuerySiegeMaking = constant63
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local22 = 0

		jobChunkRunWithoutJobSystemDelegate2..ctor(local22, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleSiegeMakingEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local23 = 0
		ulong local24 = 0
		System.Int32 constant69 = 1

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleSiegeMakingEvent", {'constant69' (constant value of type System.UInt16)}, local23, local24) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleSiegeMakingEvent_profilerMarker = intPtr2
		Unity.Entities.EntityQueryDesc[] local26 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc3 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc3..ctor()
		local26[0] = entityQueryDesc3
		Unity.Entities.ComponentType[] local29 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.CastleAttackedEvent>()
		local29[0] = componentType3
		entityQueryDesc3.All = local29

		[instruction error - managed method being called is null]
		this.<>HandleCastleAttackedEvent_entityQuery = constant90
		this._EventQueryAttacked = constant91
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local34 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local34, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.CastleAnnouncementSystem_Client/ProjectM.Shared.Systems.<>c__DisplayClass_HandleCastleAttackedEvent.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		ulong local35 = 0
		ulong local36 = 0
		System.Int32 constant97 = 1

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleCastleAttackedEvent", {'constant97' (constant value of type System.UInt16)}, local35, local36) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleCastleAttackedEvent_profilerMarker = intPtr3
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleCastleBreachedEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.CastleWallBreachedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleSiegeMakingEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NewSiegeWeapon>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.CastleAnnouncementSystem_Client
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleCastleAttackedEvent_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.CastleAttackedEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


