Type: RoomRoofDebugSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	System.Void OnCreate()

		base.RequireSingletonForUpdate<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	System.Void OnUpdate()
		System.Int32 104 = 104
		ulong local3 = 0

		ProjectM.Roofs.EnableRoomRoofDebuggingSingleton singleton = .GetSingleton<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()

		System.Boolean isReadOnly = base.IsReadOnly
		System.Int32 104 = 104

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local11 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant22 != 0)
            goto INSN_182CA241F
        endif

		[instruction error - managed method being called is null]
		return

		INSN_182CA241F:



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 3
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local7[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local7[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Roofs.RoofTileData>()
		local7[2] = componentType3
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant34
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local14 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local14, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.CastleBuilding.RoomRoofDebugSystem/ProjectM.CastleBuilding.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local18 = 0
		ulong local19 = 0
		System.Int32 constant44 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant44' (constant value of type System.UInt16)}, local18, local19) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local21 = 1
		Unity.Entities.ComponentType[] local22 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Roofs.EnableRoomRoofDebuggingSingleton>()
		local22[0] = componentType4

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_EnableRoomRoofDebuggingSingleton_2 = constant52
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Rotation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Roofs.RoofTileData>()
		local4[2] = componentType3
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant31
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CastleBuilding.RoomRoofDebugSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000000E5$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


