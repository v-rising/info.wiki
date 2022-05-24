Type: MountInventorySystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.Network.UserActivityGridSystem existingSystem = world.GetExistingSystem<ProjectM.Network.UserActivityGridSystem>()
		this._UserActivityGridSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	System.Void OnUpdate()

		Unity.Entities.BufferFromEntity`1<ProjectM.Network.OnlySyncToUserBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.Network.OnlySyncToUserBuffer>()
		  = bufferFromEntity.
		ProjectM.Network.UserActivityGridSystem _UserActivityGridSystem = this._UserActivityGridSystem

		ProjectM.Network.UserActivityGrid userActivityGrid = .GetUserActivityGrid()
		Unity.Collections.NativeArray`1<ProjectM.Network.UserBitMask128> bitMaskGrid = userActivityGrid.BitMaskGrid
		Unity.Collections.NativeArray`1<Unity.Mathematics.float2> userPositionFromUserIndex = userActivityGrid.UserPositionFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> userEntityFromUserIndex = userActivityGrid.UserEntityFromUserIndex
		Unity.Collections.NativeArray`1<Unity.Entities.Entity> controlledEntityFromUserIndex = userActivityGrid.ControlledEntityFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> userEntityNetworkIdFromUserIndex = userActivityGrid.UserEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> controlledEntityNetworkIdFromUserIndex = userActivityGrid.ControlledEntityNetworkIdFromUserIndex
		Unity.Collections.NativeArray`1<ProjectM.Network.NetworkId> inputDataEntityNetworkIdFromUserIndex = userActivityGrid.InputDataEntityNetworkIdFromUserIndex
		Unity.Mathematics.float2 offset = userActivityGrid.Offset
		ulong local22 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local30 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant29 != 0)
            goto INSN_18240D066
        endif

		.WriteToDisplayClass()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_18240D066:



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.MountInventorySystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.MountInventorySystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadWrite<ProjectM.Mountable>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Transforms.Translation>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FeedableInventory>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InventoryOwner>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisabledDueToNoPlayersInRange>()
		local9[0] = componentType5
		entityQueryDesc.None = local9
		entityQueryDesc.Options = 2

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MountInventorySystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000BBB$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


