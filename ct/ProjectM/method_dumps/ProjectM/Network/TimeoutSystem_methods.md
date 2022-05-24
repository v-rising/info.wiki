Type: TimeoutSystem


	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	System.Void OnCreate()
		ulong local1 = 0
		System.Int32 8 = 8
		System.Int32 4 = 4

		..ctor(8, 4) //(Int32 initialCapacity, Allocator allocator)
		this._EntitiesToDisable = local1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	System.Void OnDestroy()

		.Dispose()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	System.Void OnUpdate()
		. = 18446744073709551614
		ulong local1 = 0

		Unity.Entities.World world = base.World

		Unity.Core.TimeData time = world.Time
		Unity.Collections.NativeList`1<Unity.Entities.Entity> _EntitiesToDisable = this._EntitiesToDisable

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities
		ulong local10 = 0

		.ScheduleTimeInitialize(this, local1) //(TimeoutSystem componentSystem, <>c__DisplayClass3_0& displayClass)

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local14 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0>(local10, <>OnUpdate_LambdaJob0_entityQuery, s_RunWithoutJobSystemDelegateFieldNoBurst) //(T& jobData, EntityQuery query, JobChunkRunWithoutJobSystemDelegate functionPointer)
		ulong local19 = 0

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample(local10) //(IntPtr markerPtr)

		if (constant18 != 0)
            goto INSN_182C37A79
        endif

		[instruction error - managed method being called is null]

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_182C37A57
        endif

		System.Int32 length2 = .Length

		if (length2 <= 0)
            goto INSN_182C37A46
        endif

		Unity.Entities.EntityManager entityManager = .EntityManager

		Unity.Entities.Entity item = .Item

		ProjectM.Network.TimeoutSystem.DisableRecursive(entityManager, item) //(EntityManager entityManager, Entity entity)
		local19 += 1

		System.Int32 length3 = .Length

		INSN_182C37A46:

		.Clear()

		INSN_182C37A57:
		return
		throw new System.NullReferenceException()

		INSN_182C37A79:



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	static System.Void DisableRecursive(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		System.Boolean boolean = .HasComponent<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)
		ulong local4 = 0

		if (boolean == False)

		    ProjectM.Network.TimeoutSystem.DisableEntity()
		else

		    Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer = .GetBuffer<Unity.Entities.LinkedEntityGroup>(entity) //(Entity entity)

		    System.Int32 length = .Length

		    if (length > 0)

		        Unity.Entities.LinkedEntityGroup item = .Item

		        ProjectM.Network.TimeoutSystem.DisableEntity()

		        Unity.Entities.DynamicBuffer`1<Unity.Entities.LinkedEntityGroup> buffer2 = .GetBuffer<Unity.Entities.LinkedEntityGroup>()
		        local4 += 1

		        System.Int32 length2 = .Length
		    endif
            
		endif
        

		System.Boolean boolean2 = .HasComponent<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_182C374EA
        endif

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer3 = .GetBuffer<ProjectM.AttachedBuffer>(entity) //(Entity entity)

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_182C374EA
        endif

		T item2 = .Item
		  = .

		ProjectM.Network.TimeoutSystem.DisableRecursive()

		Unity.Entities.DynamicBuffer`1<ProjectM.AttachedBuffer> buffer4 = .GetBuffer<ProjectM.AttachedBuffer>()
		local4 += 1

		System.Int32 length4 = .Length

		INSN_182C374EA:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	static System.Void DisableEntity(Unity.Entities.EntityManager entityManager, Unity.Entities.Entity entity)

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.Disabled>()

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.DisabledDueToTimeout>()
		ulong local4 = 0

		..ctor(componentType, componentType2) //(ComponentType a, ComponentType b)

		.AddComponents(entity, local4) //(Entity entity, ComponentTypes types)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	System.Void OnCreateForCompiler()

		base..ctor()
		System.Int64 local2 = 1
		Unity.Entities.EntityQueryDesc[] local3 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local3[0] = entityQueryDesc
		System.Int64 local6 = 1
		Unity.Entities.ComponentType[] local7 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkedTimeout>()
		local7[0] = componentType
		entityQueryDesc.All = local7

		[instruction error - managed method being called is null]
		this.<>OnUpdate_LambdaJob0_entityQuery = constant26
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local12 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local12, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Network.TimeoutSystem/ProjectM.Network.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local16 = 0
		ulong local17 = 0
		System.Int32 constant36 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant36' (constant value of type System.UInt16)}, local16, local17) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.Network.NetworkedTimeout>()
		local4[0] = componentType
		entityQueryDesc.All = local4

		[instruction error - managed method being called is null]
		componentSystem. = constant25
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Network.TimeoutSystem
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_00002B51$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


