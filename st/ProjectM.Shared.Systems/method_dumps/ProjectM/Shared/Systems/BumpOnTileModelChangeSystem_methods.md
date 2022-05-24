Type: BumpOnTileModelChangeSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.UpdateTilePositionSystem existingSystem = world.GetExistingSystem<ProjectM.UpdateTilePositionSystem>()
		this._UpdateLastTilePositionSystem = existingSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0
		ProjectM.UpdateTilePositionSystem _UpdateLastTilePositionSystem = this._UpdateLastTilePositionSystem
		Unity.Jobs.JobHandle _WriterHandle = _UpdateLastTilePositionSystem._WriterHandle
		Unity.Collections.NativeQueue`1<ProjectM.ManualTileModelUpdate> _ManualDirtyEvents = _UpdateLastTilePositionSystem._ManualDirtyEvents

		.Complete()

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local9 = 0

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local13 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.BumpOnTileModelChangeSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Shared.Systems.BumpOnTileModelChangeSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(local9, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local9) //(IntPtr markerPtr)

		if (constant16 != 0)
            goto INSN_180F96CC2
        endif
		return

		INSN_180F96CC2:



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Shared.Systems.BumpOnTileModelChangeSystem.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant8
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Shared.Systems.BumpOnTileModelChangeSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Shared.Systems.BumpOnTileModelChangeSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Shared.Systems.BumpOnTileModelChangeSystem/ProjectM.Shared.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		System.Int32 constant18 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant18' (constant value of type System.UInt16)}, local10, local11) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		ulong local1 = 0
		System.Int32 1 = 1
		Unity.Entities.EntityQueryDesc[] local2 = new Unity.Entities.EntityQueryDesc[0]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local2[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local5 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Tiles.TileModel>()
		local5[0] = componentType
		entityQueryDesc.All = local5
		entityQueryDesc.Options = 16

		[instruction error - managed method being called is null]
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadWrite<ProjectM.Tiles.TileModel>()
		local9[0] = componentType2

		.SetChangedVersionFilter(local9) //(ComponentType[] componentType)
		componentSystem. = local8
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Shared.Systems.BumpOnTileModelChangeSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_0000009C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


