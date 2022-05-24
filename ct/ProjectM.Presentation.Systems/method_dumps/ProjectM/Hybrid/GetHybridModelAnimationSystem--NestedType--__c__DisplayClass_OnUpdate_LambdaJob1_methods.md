Type: <>c__DisplayClass_OnUpdate_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimatorPlayAnimationBuffer> playAnimationBuffer, Unity.Entities.DynamicBuffer`1<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer> animationLayerToAnimatorLayerBuffer, ProjectM.Hybrid.AnimatorNewState& newState, ProjectM.Hybrid.AnimatorLastState& lastState)
		ulong local7 = 0

		playAnimationBuffer.Clear()
		ulong local8 = 0

		if ( != local8)
		endif
        
		  = playAnimationBuffer.

		if ( == 0)
            goto INSN_1821F7CCA
        endif

		if ( == 0)
            goto INSN_1821F7CCA
        endif

		if ( == 0)
            goto INSN_1821F7CCA
        endif

		INSN_1821F7CCA:

		System.Boolean boolean = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetAnimatorLayer()

		if (boolean == False)
            goto INSN_1821F7D04
        endif
		ulong local13 = 0

		INSN_1821F7D04:

		if (1 != 0)
            goto INSN_1821F7EDD
        endif

		if ( == 1)
            goto INSN_1821F84FD
        endif

		if ( != 1)
            goto INSN_1821F84FD
        endif
		ulong local14 = 0

		System.Boolean boolean2 = .HasComponent(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_1821F7D91
        endif

		T item = .Item
		  = .

		INSN_1821F7D91:

		if (local14 == 0)
            goto INSN_1821F84FD
        endif
		System.Int32 1 = 1

		System.Boolean boolean3 = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetAnimatorLayer()

		if (boolean3 != False)
            goto INSN_1821F7E01
        endif

		System.Boolean boolean4 = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetAnimatorLayer()

		if (boolean4 == False)
            goto INSN_1821F7ED1
        endif

		INSN_1821F7E01:
		ulong local26 = 0

		INSN_1821F7ED1:
		. = 1

		INSN_1821F7EDD:

		if ( != 0)
            goto INSN_1821F7EEE
        endif

		INSN_1821F7EEE:

		System.Boolean boolean5 = Unity.Collections.FixedString128.op_Equality(local14, local26) //(FixedString128& a, FixedString128& b)

		if (local13 == boolean5)
            goto INSN_1821F7F83
        endif

		if ( != 0)
            goto INSN_1821F80F6
        endif

		INSN_1821F7F83:

		System.Boolean boolean6 = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetUpperBodyLayerOrFallbackToFullBody()

		if (boolean6 == False)
            goto INSN_1821F80F6
        endif
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.

		if (boolean5 == False)
            goto INSN_1821F8052
        endif

		INSN_1821F8052:
		  = local14.
		  = local14.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.

		System.Int32 int32 = .Add(local26) //(T elem)

		INSN_1821F80F6:
		ulong local34 = 0

		if ( != 0)
            goto INSN_1821F83C5
        endif

		if ( == local34)
            goto INSN_1821F823D
        endif

		System.Boolean boolean7 = .HasComponent(entity) //(Entity entity)

		if (boolean7 == False)
            goto INSN_1821F823A
        endif

		T item2 = .Item
		  = .

		if (item2 == 0)
            goto INSN_1821F823A
        endif

		if ( == 0)
            goto INSN_1821F83C5
        endif

		if ( != 0)
            goto INSN_1821F83C5
        endif
		System.Int32 1 = 1

		System.Boolean boolean8 = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetAnimatorLayer()

		if (boolean8 == False)
            goto INSN_1821F83C5
        endif
		  = local14.
		  = local14.
		  = local14.
		  = local14.

		INSN_1821F823A:

		INSN_1821F823D:

		if (boolean5 == False)
            goto INSN_1821F824F
        endif

		if ( != 0)
            goto INSN_1821F83C5
        endif

		INSN_1821F824F:
		System.Int32 1 = 1

		System.Boolean boolean9 = ProjectM.Hybrid.GetHybridModelAnimationSystem.TryGetAnimatorLayer()

		if (boolean9 == False)
            goto INSN_1821F83C5
        endif
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.

		if (boolean5 == False)
            goto INSN_1821F831D
        endif

		INSN_1821F831D:
		  = local14.
		  = local14.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.

		INSN_1821F83C5:
		  = local14.
		  = local14.
		  = local14.

		if (constant76 != 0)
            goto INSN_1821F83EE
        endif

		INSN_1821F83EE:
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local14.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.
		  = local7.

		INSN_1821F84FD:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.Hybrid.GetHybridModelAnimationSystem/<>c__DisplayClass1_0& displayClass)
		System.Single time = displayClass.time
		this.time = time
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.Hybrid.GetHybridModelAnimationSystem/<>c__DisplayClass1_0& displayClass)
		displayClass.time = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.Hybrid.AnimationLayerToAnimatorLayerBuffer> runtime_animationLayerToAnimatorLayerBuffer = runtimes.runtime_animationLayerToAnimatorLayerBuffer
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer2 = .For()

		    ProjectM.Hybrid.AnimatorNewState animatorNewState = .For(local5) //(Int32 i)

		    ProjectM.Hybrid.AnimatorLastState animatorLastState = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.Hybrid.GetHybridModelAnimationSystem componentSystem, ProjectM.Hybrid.GetHybridModelAnimationSystem/<>c__DisplayClass1_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GetHybridModelAnimationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass1_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Hybrid.HybridModelLocomotionData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Hybrid.HybridModelLocomotionData>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_HybridModelLocomotionData_0 = constant10
		this._ComponentDataFromEntity_HybridModelLocomotionData_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1/ProjectM.Hybrid.RunWithoutJobSystem_00000053$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1 <>c__DisplayClass_OnUpdate_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Hybrid.GetHybridModelAnimationSystem/ProjectM.Hybrid.<>c__DisplayClass_OnUpdate_LambdaJob1>()
		return


