Type: PvPToggleChatSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.PostUpdateBarrier existingSystem = world.GetExistingSystem<ProjectM.PostUpdateBarrier>()
		this._PostUpdateBarrier = existingSystem

		RandomLocalizationKeys randomLocalizationKeys = UnityEngine.Resources.Load<RandomLocalizationKeys>("RandomLocalizationKeys") //(String path)
		this._RandomLocalizationKeys = randomLocalizationKeys
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ulong local2 = 0
		ProjectM.PostUpdateBarrier _PostUpdateBarrier = this._PostUpdateBarrier

		[instruction error - managed method being called is null]
		RandomLocalizationKeys _RandomLocalizationKeys = this._RandomLocalizationKeys

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>HandleServantMissionStartedEvents_entityQuery = this.<>HandleServantMissionStartedEvents_entityQuery
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>HandleServantMissionStartedEvents_profilerMarker = this.<>HandleServantMissionStartedEvents_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents>(local9, <>HandleServantMissionStartedEvents_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant17 == 0)

		    [instruction error - managed method being called is null]

		    Unity.Entities.EntityManager entityManager = .EntityManager

		    .DestroyEntity()
		    return
		    throw new System.NullReferenceException()
		endif
        



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.PvPToggleEvent>()
		local5[0] = componentType
		entityQueryDesc.All = local5

		[instruction error - managed method being called is null]
		this.<>HandleServantMissionStartedEvents_entityQuery = constant28
		this._ToggleEventsQuery = constant29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local10 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local10, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.PvPToggleChatSystem/ProjectM.Shared.Systems.<>c__DisplayClass_HandleServantMissionStartedEvents.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant35 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("HandleServantMissionStartedEvents", {'constant35' (constant value of type System.UInt16)}, local11, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>HandleServantMissionStartedEvents_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.PvPToggleChatSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForHandleServantMissionStartedEvents_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.PvPToggleEvent>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()


