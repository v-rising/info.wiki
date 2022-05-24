Type: Apply_BuffModificationsSystem_Server


	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	System.Void OnCreate()

		Unity.Entities.World world = base.World

		ProjectM.ModificationSystem orCreateSystem = world.GetOrCreateSystem<ProjectM.ModificationSystem>()
		this._ModificationSystem = orCreateSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	System.Void OnUpdate()
		ulong local47 = 0
		ulong local50 = 0
		System.Int32 2 = 2

		..ctor(2) //(Allocator label)
		ProjectM.ModificationSystem _ModificationSystem = this._ModificationSystem

		ProjectM.ModificationStructure modificationStruct = .GetModificationStruct()
		Unity.Collections.NativeMultiHashMap`2<Unity.Entities.Entity,Unity.Entities.Entity> modificationReferences = modificationStruct.ModificationReferences

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Movement> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Movement>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache

		Unity.Entities.BufferFromEntity`1<ProjectM.IntModificationBuffer> bufferFromEntity = .GetBufferFromEntity<ProjectM.IntModificationBuffer>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.BoolModificationBuffer> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.BoolModificationBuffer>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.FloatModificationBuffer> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.FloatModificationBuffer>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.EntityModificationBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.EntityModificationBuffer>()
		  = bufferFromEntity4.

		Unity.Entities.CodeGeneratedJobForEach.ForEachLambdaJobDescription entities = base.Entities

		.ScheduleTimeInitialize()

		base.CompleteDependency()
		Unity.Entities.EntityQuery <>OnUpdate_LambdaJob0_entityQuery = this.<>OnUpdate_LambdaJob0_entityQuery
		ulong local80 = 0

		System.Boolean jobCompilerEnabled = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled != False)
		     += 8
		endif
        
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst
		Unity.Profiling.ProfilerMarker <>OnUpdate_LambdaJob0_profilerMarker = this.<>OnUpdate_LambdaJob0_profilerMarker

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		System.Int64 local86 = 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant124 != 0)
            goto INSN_1826F8FAD
        endif

		if (local86 == 0)
            goto INSN_1826F74C2
        endif
		System.UInt32 local88 = local86 - 1

		INSN_1826F74C2:

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.AbilityBar_Shared> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.AbilityBar_Shared>()
		Unity.Entities.LookupCache m_Cache2 = componentDataFromEntity2.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local99 = 0

		System.Boolean jobCompilerEnabled2 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled2 == False)
            goto INSN_1826F7570
        endif
		 += 8

		INSN_1826F7570:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant143 != 0)
            goto INSN_1826F8FB8
        endif

		if (local88 == 0)
            goto INSN_1826F7605
        endif
		System.UInt32 local105 = local88 - 1
		local88 = local105
		if ( == 467) local88 = local105

		INSN_1826F7605:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local112 = 0

		System.Boolean jobCompilerEnabled3 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled3 == False)
            goto INSN_1826F7682
        endif
		 += 8

		INSN_1826F7682:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant159 != 0)
            goto INSN_1826F8FC3
        endif

		if (local88 == 0)
            goto INSN_1826F7717
        endif
		System.UInt32 local118 = local88 - 1
		local88 = local118
		if ( == 612) local88 = local118

		INSN_1826F7717:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.TargetDirection> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.TargetDirection>()
		Unity.Entities.LookupCache m_Cache3 = componentDataFromEntity3.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local129 = 0

		System.Boolean jobCompilerEnabled4 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled4 == False)
            goto INSN_1826F77C5
        endif
		 += 8

		INSN_1826F77C5:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant178 != 0)
            goto INSN_1826F8FCE
        endif

		if (local88 == 0)
            goto INSN_1826F785A
        endif
		System.UInt32 local135 = local88 - 1
		local88 = local135
		if ( == 780) local88 = local135

		INSN_1826F785A:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.MapCollision> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.MapCollision>()
		Unity.Entities.LookupCache m_Cache4 = componentDataFromEntity4.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local146 = 0

		System.Boolean jobCompilerEnabled5 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled5 == False)
            goto INSN_1826F790B
        endif
		 += 8

		INSN_1826F790B:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant197 != 0)
            goto INSN_1826F8FD9
        endif

		if (local88 == 0)
            goto INSN_1826F79A6
        endif
		System.UInt32 local152 = local88 - 1
		local88 = local152
		if ( == 948) local88 = local152

		INSN_1826F79A6:

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local159 = 0

		System.Boolean jobCompilerEnabled6 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled6 == False)
            goto INSN_1826F7A26
        endif
		 += 8

		INSN_1826F7A26:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant213 != 0)
            goto INSN_1826F8FE4
        endif

		if (local88 == 0)
            goto INSN_1826F7AC1
        endif
		System.UInt32 local165 = local88 - 1
		local88 = local165
		if ( == 0x445) local88 = local165

		INSN_1826F7AC1:

		[instruction error - managed method being called is null]

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.DynamicCollision> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.DynamicCollision>()
		Unity.Entities.LookupCache m_Cache5 = componentDataFromEntity5.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local176 = 0

		System.Boolean jobCompilerEnabled7 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled7 == False)
            goto INSN_1826F7B72
        endif
		 += 8

		INSN_1826F7B72:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant232 != 0)
            goto INSN_1826F8FEF
        endif

		if (local88 == 0)
            goto INSN_1826F7C0D
        endif
		System.UInt32 local182 = local88 - 1
		local88 = local182
		if ( == 0x4ED) local88 = local182

		INSN_1826F7C0D:

		.WriteToDisplayClass()

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local189 = 0

		System.Boolean jobCompilerEnabled8 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled8 == False)
            goto INSN_1826F7C8D
        endif
		 += 8

		INSN_1826F7C8D:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant248 != 0)
            goto INSN_1826F8FFA
        endif

		if (local88 == 0)
            goto INSN_1826F7D28
        endif
		System.UInt32 local195 = local88 - 1
		local88 = local195
		if ( == 0x57E) local88 = local195

		INSN_1826F7D28:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Height> componentDataFromEntity6 = .GetComponentDataFromEntity<ProjectM.Height>()
		Unity.Entities.LookupCache m_Cache6 = componentDataFromEntity6.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local206 = 0

		System.Boolean jobCompilerEnabled9 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled9 == False)
            goto INSN_1826F7DD9
        endif
		 += 8

		INSN_1826F7DD9:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst9 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant267 != 0)
            goto INSN_1826F9005
        endif

		if (local88 == 0)
            goto INSN_1826F7E74
        endif
		System.UInt32 local212 = local88 - 1
		local88 = local212
		if ( == 0x626) local88 = local212

		INSN_1826F7E74:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Invulnerable> componentDataFromEntity7 = .GetComponentDataFromEntity<ProjectM.Invulnerable>()
		Unity.Entities.LookupCache m_Cache7 = componentDataFromEntity7.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local223 = 0

		System.Boolean jobCompilerEnabled10 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled

		if (jobCompilerEnabled10 == False)
            goto INSN_1826F7F25
        endif
		 += 8

		INSN_1826F7F25:
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst10 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.BeginSample()

		Unity.Entities.InternalCompilerInterface.RunJobChunk<ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9>()
		local88 += 1

		Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.EndSample()

		if (constant286 != 0)
            goto INSN_1826F9010
        endif

		if (local88 == 0)
            goto INSN_1826F7FC0
        endif
		System.UInt32 local229 = local88 - 1
		local88 = local229
		if ( == 0x6CE) local88 = local229

		INSN_1826F7FC0:

		.WriteToDisplayClass()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Immaterial> componentDataFromEntity8 = .GetComponentDataFromEntity<ProjectM.Immaterial>()
		Unity.Entities.LookupCache m_Cache8 = componentDataFromEntity8.m_Cache

		[instruction error - managed method being called is null]

		.ScheduleTimeInitialize()

		.CompleteDependency()
		ulong local240 = 0

		System.Boolean jobCompilerEnabled11 = Unity.Jobs.LowLevel.Unsafe.JobsUtility.JobCompilerEnabled



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	System.Void OnCreateForCompiler()

		base..ctor()

		Unity.Entities.EntityQuery entityQuery = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob0_From()
		this.<>OnUpdate_LambdaJob0_entityQuery = constant71
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local6 = 0

		jobChunkRunWithoutJobSystemDelegate..ctor(local6, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate2 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate2
		ulong local10 = 0
		ulong local11 = 0
		ulong local12 = 0
		System.Int32 constant81 = 1

		System.IntPtr intPtr = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob0", {'constant81' (constant value of type System.UInt16)}, local10, local12) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob0_profilerMarker = intPtr

		Unity.Entities.EntityQuery entityQuery2 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob1_From()
		this.<>OnUpdate_LambdaJob1_entityQuery = constant83
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate3 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local18 = 0

		jobChunkRunWithoutJobSystemDelegate3..ctor(local18, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate3
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst2 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate4 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst2) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob1.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate4
		System.Int32 constant93 = 1
		ulong local22 = 0
		ulong local23 = 0

		System.IntPtr intPtr2 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob1", {'constant93' (constant value of type System.UInt16)}, local22, local23) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob1_profilerMarker = intPtr2

		Unity.Entities.EntityQuery entityQuery3 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob2_From()
		this.<>OnUpdate_LambdaJob2_entityQuery = constant95
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate5 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local29 = 0

		jobChunkRunWithoutJobSystemDelegate5..ctor(local29, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate5
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst3 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate6 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst3) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate6
		System.Int32 constant105 = 1
		ulong local33 = 0
		ulong local34 = 0

		System.IntPtr intPtr3 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob2", {'constant105' (constant value of type System.UInt16)}, local33, local34) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob2_profilerMarker = intPtr3

		Unity.Entities.EntityQuery entityQuery4 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob3_From()
		this.<>OnUpdate_LambdaJob3_entityQuery = constant107
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate7 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local40 = 0

		jobChunkRunWithoutJobSystemDelegate7..ctor(local40, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate7
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst4 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate8 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst4) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob3.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate8
		System.Int32 constant117 = 1
		ulong local44 = 0
		ulong local45 = 0

		System.IntPtr intPtr4 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob3", {'constant117' (constant value of type System.UInt16)}, local44, local45) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob3_profilerMarker = intPtr4

		Unity.Entities.EntityQuery entityQuery5 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob4_From()
		this.<>OnUpdate_LambdaJob4_entityQuery = constant119
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate9 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local51 = 0

		jobChunkRunWithoutJobSystemDelegate9..ctor(local51, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate9
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst5 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate10 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst5) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob4.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate10
		System.Int32 constant129 = 1
		ulong local55 = 0
		ulong local56 = 0

		System.IntPtr intPtr5 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob4", {'constant129' (constant value of type System.UInt16)}, local55, local56) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob4_profilerMarker = intPtr5

		Unity.Entities.EntityQuery entityQuery6 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob5_From()
		this.<>OnUpdate_LambdaJob5_entityQuery = constant131
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate11 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local62 = 0

		jobChunkRunWithoutJobSystemDelegate11..ctor(local62, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate11
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst6 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate12 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst6) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob5.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate12
		System.Int32 constant141 = 1
		ulong local66 = 0
		ulong local67 = 0

		System.IntPtr intPtr6 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob5", {'constant141' (constant value of type System.UInt16)}, local66, local67) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob5_profilerMarker = intPtr6

		Unity.Entities.EntityQuery entityQuery7 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob6_From()
		this.<>OnUpdate_LambdaJob6_entityQuery = constant143
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate13 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local73 = 0

		jobChunkRunWithoutJobSystemDelegate13..ctor(local73, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate13
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst7 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate14 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst7) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob6.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate14
		System.Int32 constant153 = 1
		ulong local77 = 0
		ulong local78 = 0

		System.IntPtr intPtr7 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob6", {'constant153' (constant value of type System.UInt16)}, local77, local78) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob6_profilerMarker = intPtr7

		Unity.Entities.EntityQuery entityQuery8 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob7_From()
		this.<>OnUpdate_LambdaJob7_entityQuery = constant155
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate15 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local84 = 0

		jobChunkRunWithoutJobSystemDelegate15..ctor(local84, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate15
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst8 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate16 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst8) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob7.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate16
		System.Int32 constant165 = 1
		ulong local88 = 0
		ulong local89 = 0

		System.IntPtr intPtr8 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob7", {'constant165' (constant value of type System.UInt16)}, local88, local89) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob7_profilerMarker = intPtr8

		Unity.Entities.EntityQuery entityQuery9 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob8_From()
		this.<>OnUpdate_LambdaJob8_entityQuery = constant167
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate17 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local95 = 0

		jobChunkRunWithoutJobSystemDelegate17..ctor(local95, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate17
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst9 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate18 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst9) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob8.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate18
		System.Int32 constant177 = 1
		ulong local99 = 0
		ulong local100 = 0

		System.IntPtr intPtr9 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob8", {'constant177' (constant value of type System.UInt16)}, local99, local100) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob8_profilerMarker = intPtr9

		Unity.Entities.EntityQuery entityQuery10 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob9_From()
		this.<>OnUpdate_LambdaJob9_entityQuery = constant179
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate19 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local106 = 0

		jobChunkRunWithoutJobSystemDelegate19..ctor(local106, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate19
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst10 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate20 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst10) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob9.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate20
		System.Int32 constant189 = 1
		ulong local110 = 0
		ulong local111 = 0

		System.IntPtr intPtr10 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob9", {'constant189' (constant value of type System.UInt16)}, local110, local111) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob9_profilerMarker = intPtr10

		Unity.Entities.EntityQuery entityQuery11 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob10_From()
		this.<>OnUpdate_LambdaJob10_entityQuery = constant191
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate21 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local117 = 0

		jobChunkRunWithoutJobSystemDelegate21..ctor(local117, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate21
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst11 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate22 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst11) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob10.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate22
		ulong local121 = 0
		System.Int32 constant201 = 1
		ulong local122 = 0

		System.IntPtr intPtr11 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob10", {'constant201' (constant value of type System.UInt16)}, local121, local122) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob10_profilerMarker = intPtr11

		Unity.Entities.EntityQuery entityQuery12 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob11_From()
		this.<>OnUpdate_LambdaJob11_entityQuery = constant203
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate23 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local128 = 0

		jobChunkRunWithoutJobSystemDelegate23..ctor(local128, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate23
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst12 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate24 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst12) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob11.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate24
		System.Int32 constant213 = 1
		ulong local132 = 0
		ulong local133 = 0

		System.IntPtr intPtr12 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob11", {'constant213' (constant value of type System.UInt16)}, local132, local133) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob11_profilerMarker = intPtr12

		Unity.Entities.EntityQuery entityQuery13 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob12_From()
		this.<>OnUpdate_LambdaJob12_entityQuery = constant215
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate25 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local139 = 0

		jobChunkRunWithoutJobSystemDelegate25..ctor(local139, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate25
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst13 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate26 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst13) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob12.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate26
		System.Int32 constant225 = 1
		ulong local143 = 0
		ulong local144 = 0

		System.IntPtr intPtr13 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob12", {'constant225' (constant value of type System.UInt16)}, local143, local144) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob12_profilerMarker = intPtr13

		Unity.Entities.EntityQuery entityQuery14 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob13_From()
		this.<>OnUpdate_LambdaJob13_entityQuery = constant227
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate27 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local150 = 0

		jobChunkRunWithoutJobSystemDelegate27..ctor(local150, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate27
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst14 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate28 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst14) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob13.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate28
		System.Int32 constant237 = 1
		ulong local154 = 0
		ulong local155 = 0

		System.IntPtr intPtr14 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob13", {'constant237' (constant value of type System.UInt16)}, local154, local155) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob13_profilerMarker = intPtr14

		Unity.Entities.EntityQuery entityQuery15 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob14_From()
		this.<>OnUpdate_LambdaJob14_entityQuery = constant239
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate29 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local161 = 0

		jobChunkRunWithoutJobSystemDelegate29..ctor(local161, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate29
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst15 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate30 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst15) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob14.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate30
		System.Int32 constant249 = 1
		ulong local165 = 0
		ulong local166 = 0

		System.IntPtr intPtr15 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob14", {'constant249' (constant value of type System.UInt16)}, local165, local166) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob14_profilerMarker = intPtr15

		Unity.Entities.EntityQuery entityQuery16 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob15_From()
		this.<>OnUpdate_LambdaJob15_entityQuery = constant251
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate31 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local172 = 0

		jobChunkRunWithoutJobSystemDelegate31..ctor(local172, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob15.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate31
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst16 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob15.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate32 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst16) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob15.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate32
		System.Int32 constant261 = 1
		ulong local176 = 0
		ulong local177 = 0

		System.IntPtr intPtr16 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob15", {'constant261' (constant value of type System.UInt16)}, local176, local177) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob15_profilerMarker = intPtr16

		Unity.Entities.EntityQuery entityQuery17 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob16_From()
		this.<>OnUpdate_LambdaJob16_entityQuery = constant263
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate33 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local183 = 0

		jobChunkRunWithoutJobSystemDelegate33..ctor(local183, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob16.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate33
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst17 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob16.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate34 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst17) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob16.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate34
		System.Int32 constant273 = 1
		ulong local187 = 0
		ulong local188 = 0

		System.IntPtr intPtr17 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob16", {'constant273' (constant value of type System.UInt16)}, local187, local188) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob16_profilerMarker = intPtr17

		Unity.Entities.EntityQuery entityQuery18 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob17_From()
		this.<>OnUpdate_LambdaJob17_entityQuery = constant275
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate35 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local194 = 0

		jobChunkRunWithoutJobSystemDelegate35..ctor(local194, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob17.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate35
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst18 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob17.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate36 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst18) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob17.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate36
		System.Int32 constant285 = 1
		ulong local198 = 0
		ulong local199 = 0

		System.IntPtr intPtr18 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob17", {'constant285' (constant value of type System.UInt16)}, local198, local199) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob17_profilerMarker = intPtr18

		Unity.Entities.EntityQuery entityQuery19 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob18_From()
		this.<>OnUpdate_LambdaJob18_entityQuery = constant287
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate37 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local205 = 0

		jobChunkRunWithoutJobSystemDelegate37..ctor(local205, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob18.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate37
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst19 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob18.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate38 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst19) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob18.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate38
		System.Int32 constant297 = 1
		ulong local209 = 0
		ulong local210 = 0

		System.IntPtr intPtr19 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob18", {'constant297' (constant value of type System.UInt16)}, local209, local210) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob18_profilerMarker = intPtr19

		Unity.Entities.EntityQuery entityQuery20 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob19_From()
		this.<>OnUpdate_LambdaJob19_entityQuery = constant299
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate39 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local216 = 0

		jobChunkRunWithoutJobSystemDelegate39..ctor(local216, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob19.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate39
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst20 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob19.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate40 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst20) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob19.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate40
		System.Int32 constant309 = 1
		ulong local220 = 0
		ulong local221 = 0

		System.IntPtr intPtr20 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob19", {'constant309' (constant value of type System.UInt16)}, local220, local221) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob19_profilerMarker = intPtr20

		Unity.Entities.EntityQuery entityQuery21 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob20_From()
		this.<>OnUpdate_LambdaJob20_entityQuery = constant311
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate41 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local227 = 0

		jobChunkRunWithoutJobSystemDelegate41..ctor(local227, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob20.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate41
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst21 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob20.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate42 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst21) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob20.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate42
		System.Int32 constant321 = 1
		ulong local231 = 0
		ulong local232 = 0

		System.IntPtr intPtr21 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob20", {'constant321' (constant value of type System.UInt16)}, local231, local232) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob20_profilerMarker = intPtr21

		Unity.Entities.EntityQuery entityQuery22 = ProjectM.Apply_BuffModificationsSystem_Server.<>GetEntityQuery_ForOnUpdate_LambdaJob21_From()
		this.<>OnUpdate_LambdaJob21_entityQuery = constant323
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate43 = new Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate()
		ulong local238 = 0

		jobChunkRunWithoutJobSystemDelegate43..ctor(local238, {'RunWithoutJobSystem' (constant value of type Mono.Cecil.MethodReference)}) //(Object object, IntPtr method)
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate43
		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate s_RunWithoutJobSystemDelegateFieldNoBurst22 = ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21.s_RunWithoutJobSystemDelegateFieldNoBurst

		Unity.Entities.InternalCompilerInterface/JobChunkRunWithoutJobSystemDelegate jobChunkRunWithoutJobSystemDelegate44 = Unity.Entities.InternalCompilerInterface.BurstCompile(s_RunWithoutJobSystemDelegateFieldNoBurst22) //(JobChunkRunWithoutJobSystemDelegate d)
		 += 8
		ProjectM.Apply_BuffModificationsSystem_Server/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob21.s_RunWithoutJobSystemDelegateFieldNoBurst = jobChunkRunWithoutJobSystemDelegate44
		System.Int32 constant333 = 1
		ulong local242 = 0
		ulong local243 = 0

		System.IntPtr intPtr22 = Unity.Profiling.LowLevel.Unsafe.ProfilerUnsafeUtility.CreateMarker("OnUpdate_LambdaJob21", {'constant333' (constant value of type System.UInt16)}, local242, local243) //(String name, UInt16 categoryId, MarkerFlags flags, Int32 metadataCount)
		this.<>OnUpdate_LambdaJob21_profilerMarker = intPtr22
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob0_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.MovementImpairBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.MovementImpairModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob1_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AbilityCastImpairBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AbilityCastImpairModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob2_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.LimitAbilityPriorityBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.LimitAbilityPriorityModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob3_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.RotationImpairBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.RotationImpairModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob4_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableMapCollisionBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisableMapCollisionModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob5_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FlyOnlyMapCollisionBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FlyOnlyMapCollisionModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob6_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableDynamicCollisionBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisableDynamicCollisionModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob7_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.SetDynamicCollisionHardnessBuff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.SetDynamicCollisionHardnessModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob8_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableHeightCorrectionBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisableHeightCorrectionModificationData>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob9_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.InvulnerableBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.InvulnerableBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob10_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ImmaterialBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ImmaterialBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob11_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.KeepMountBuffOnAbilityImpairBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.KeepMountBuffOnAbilityImpairBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob12_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[4]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.FollowBuffOwner>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadOnly<ProjectM.EntityOwner>()
		local4[3] = componentType4
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local9 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType5 = Unity.Entities.ComponentType.ReadWrite<ProjectM.FollowBuffOwnerModifications>()
		local9[0] = componentType5
		entityQueryDesc.None = local9

		[instruction error - managed method being called is null]
		componentSystem. = constant41
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob13_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableAggroBuff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisableAggroBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob14_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.PreventDisableBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.PreventDisableBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob15_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ImmuneToSunBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ImmuneToSunBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob16_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AlwaysInSunBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AlwaysInSunBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob17_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.DisableUnitVisibilityBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.DisableUnitVisibilityBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob18_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.ImmuneToHazardsBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ImmuneToHazardsBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob19_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<ProjectM.CanFlyBuff>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.CanFlyBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob20_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.AdjustFlyHeightBuff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.AdjustFlyHeightBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static Unity.Entities.EntityQuery <>GetEntityQuery_ForOnUpdate_LambdaJob21_From(Unity.Entities.ComponentSystemBase componentSystem)
		Unity.Entities.EntityQueryDesc[] local1 = new Unity.Entities.EntityQueryDesc[1]
		Unity.Entities.EntityQueryDesc entityQueryDesc = new Unity.Entities.EntityQueryDesc()

		entityQueryDesc..ctor()
		local1[0] = entityQueryDesc
		Unity.Entities.ComponentType[] local4 = new Unity.Entities.ComponentType[3]

		Unity.Entities.ComponentType componentType = Unity.Entities.ComponentType.ReadOnly<Unity.Entities.SpawnTag>()
		local4[0] = componentType

		Unity.Entities.ComponentType componentType2 = Unity.Entities.ComponentType.ReadOnly<ProjectM.ModifyAggroRangesBuff>()
		local4[1] = componentType2

		Unity.Entities.ComponentType componentType3 = Unity.Entities.ComponentType.ReadOnly<ProjectM.Buff>()
		local4[2] = componentType3
		entityQueryDesc.All = local4
		Unity.Entities.ComponentType[] local8 = new Unity.Entities.ComponentType[1]

		Unity.Entities.ComponentType componentType4 = Unity.Entities.ComponentType.ReadWrite<ProjectM.ModifyAggroRangesBuffModifications>()
		local8[0] = componentType4
		entityQueryDesc.None = local8

		[instruction error - managed method being called is null]
		componentSystem. = constant38
		return componentSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob0_RunWithoutJobSystem_000008CF$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob1_RunWithoutJobSystem_000008D8$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob2_RunWithoutJobSystem_000008E1$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob3_RunWithoutJobSystem_000008EA$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob4_RunWithoutJobSystem_000008F3$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob5_RunWithoutJobSystem_000008FC$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob6_RunWithoutJobSystem_00000905$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob7_RunWithoutJobSystem_0000090E$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob8_RunWithoutJobSystem_00000917$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob9_RunWithoutJobSystem_00000920$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob10_RunWithoutJobSystem_00000929$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob11_RunWithoutJobSystem_00000932$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob12_RunWithoutJobSystem_0000093B$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob13_RunWithoutJobSystem_00000944$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob14_RunWithoutJobSystem_0000094D$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob15_RunWithoutJobSystem_00000956$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob16_RunWithoutJobSystem_0000095F$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob17_RunWithoutJobSystem_00000968$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob18_RunWithoutJobSystem_00000971$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob19_RunWithoutJobSystem_0000097A$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob20_RunWithoutJobSystem_00000983$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Apply_BuffModificationsSystem_Server
	static System.Void Initialize$<>c__DisplayClass_OnUpdate_LambdaJob21_RunWithoutJobSystem_0000098C$BurstDirectCall()
		ulong local0 = 0

		local0..ctor()
		return


