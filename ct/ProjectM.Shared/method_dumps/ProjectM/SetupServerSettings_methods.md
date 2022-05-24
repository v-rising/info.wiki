Type: SetupServerSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	System.Void OnCreate()
		Unity.Entities.EntityQuery _MainQuery = this._MainQuery

		base.RequireForUpdate(_MainQuery) //(EntityQuery query)

		base.RequireSingletonForUpdate<ProjectM.ServerGameBalanceSettings>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	System.Void OnUpdate()
		ulong local7 = 0

		Unity.Entities.World world = base.World

		System.Boolean isClientWorld = ProjectM.WorldUtility.IsClientWorld(world) //(World world)

		ProjectM.ServerGameBalanceSettings singleton = .GetSingleton<ProjectM.ServerGameBalanceSettings>()

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.ModifyUnitStatBuff_DOTS> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.ModifyUnitStatBuff_DOTS>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.BlueprintRequirementBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.BlueprintRequirementBuffer>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.RecipeOutputBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.RecipeOutputBuffer>()
		  = bufferFromEntity4.

		Unity.Entities.BufferFromEntity`1<ProjectM.ItemRepairBuffer> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.ItemRepairBuffer>()
		  = bufferFromEntity5.

		Unity.Entities.BufferFromEntity`1<ProjectM.RefinementstationRecipesBuffer> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.RefinementstationRecipesBuffer>()
		  = bufferFromEntity6.

		Unity.Entities.BufferFromEntity`1<ProjectM.WorkstationRecipesBuffer> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.WorkstationRecipesBuffer>()
		  = bufferFromEntity7.
		ulong local37 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local38 = 0
		System.Int32 3 = 3

		..ctor(3) //(Allocator allocator)
		ulong local39 = 0
		System.Int64 local40 = 128
		System.Int32 3 = 3

		..ctor(local40, 3) //(Int32 capacity, Allocator allocator)
		System.Int32 4 = 4

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local47 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local53 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant69 != 0)
            goto INSN_1822B4EF3
        endif

		if (local53 == 0)
            goto INSN_1822B4DA6
        endif
		System.UInt32 local55 = local53 - 1

		INSN_1822B4DA6:

		.WriteToDisplayClass()

		Unity.Entities.World world2 = .World

		ProjectM.GameDataSystem existingSystem = world2.GetExistingSystem<ProjectM.GameDataSystem>()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		.Execute()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant83 != 0)
            goto INSN_1822B4EFE
        endif

		.WriteToDisplayClass()

		.Dispose()

		.Dispose()

		.Dispose()
		return
		throw new System.NullReferenceException()

		INSN_1822B4EF3:

		INSN_1822B4EFE:



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local7[0] = componentType
		entityQueryDesc.All = local7
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant29
		this._MainQuery = constant30
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.SetupServerSettings/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant40 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant40' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		System.Int64 local19 = 1
		Unity.Entities.EntityQueryDesc[] local20 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc2 = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc2..ctor()
		local20[0] = entityQueryDesc2
		System.Int64 local23 = 1
		Unity.Entities.ComponentType[] local24 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local24[0] = componentType2
		entityQueryDesc2.All = local24
		entityQueryDesc2.Options = 1

		[instruction error - managed method being called is null]
		ulong local27 = 0
		ulong local28 = 0
		System.Int32 constant60 = 1
		this.<>OnUpdate_LambdaJob1_entityQuery = constant59
		this._MainQuery = constant61

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant60' (constant value of type System.UInt16)}, local27, local28) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2
		System.Int64 local30 = 1
		Unity.Entities.ComponentType[] local31 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ServerGameBalanceSettings>()
		local31[0] = componentType3

		[instruction error - managed method being called is null]
		this._SingletonEntityQuery_ServerGameBalanceSettings_4 = constant71
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.RegisterPrefab>()
		local4[0] = componentType
		entityQueryDesc.All = local4
		entityQueryDesc.Options = 1

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.SetupServerSettings
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000CBA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


