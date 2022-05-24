Type: ProgressionDependencySystem


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> get_Dependencies()
		this. = constant1
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> get_ForwardDependencies()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> get_UserContentDependencies()
		this. = 
		return this



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 capacity, Allocator allocator)
		ulong local2 = 0
		this._Dependencies = local1
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 capacity, Allocator allocator)
		ulong local3 = 0
		this._ForwardDependencies = local2
		System.Int32 16 = 16
		System.Int32 4 = 4

		..ctor(16, 4) //(Int32 capacity, Allocator allocator)
		this._UserContentDependencies = local3
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	System.Void OnDestroy()

		.Dispose()

		.Dispose()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	System.Void OnUpdate()
		System.Int32 88 = 88
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> _Dependencies = this._Dependencies
		Unity.Collections.NativeMultiHashMap`2<ProjectM.PrefabGUID,ProjectM.PrefabGUID> _ForwardDependencies = this._ForwardDependencies
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.Shared.UserContentFlags> _UserContentDependencies = this._UserContentDependencies

		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionDependencyElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.ProgressionDependencyElement>()
		  = bufferFromEntity.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local19 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant23 != 0)
            goto INSN_181202DC0
        endif

		.WriteToDisplayClass()
		return

		INSN_181202DC0:



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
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
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.ProgressionDependencySystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionDependencySystem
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

	Declaring Type: ProjectM.ProgressionDependencySystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00000C3A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


