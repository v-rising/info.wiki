Type: <>c__DisplayClass_Prioritization


	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.AiPrioritization_State& aiPrioritizationState, ProjectM.AiPrioritization_Data& aiPrioritizationData, Unity.Transforms.Translation& translation, ProjectM.Behaviours.BehaviourTreeState& behaviourTreeState)

		if (constant1 == 0)
		endif
        
		Unity.Collections.NativeList`1<System.Int32> userList = this.userList
		ulong local7 = 0
		ulong local8 = 0

		System.Boolean boolean = this.TryGetDistanceSqToClosestUser()

		if (boolean != False)
            goto INSN_180B73C63
        endif

		INSN_180B73C63:

		if (aiPrioritizationState.Updated == local7)
            goto INSN_180B73C79
        endif
		aiPrioritizationState.AccumulatedPriority = local7
		aiPrioritizationState.Updated = local7

		INSN_180B73C79:

		if (this == 8)
            goto INSN_180B73CA7
        endif

		if (this == 0x40000)
            goto INSN_180B73CA7
        endif

		if (local7 != 0)
            goto INSN_180B73CA7
        endif

		INSN_180B73CA7:
		System.Int64 local13 = 5
		System.Single deltaTime = this.deltaTime
		aiPrioritizationState.AccumulatedDeltaTime = deltaTime

		.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void ReadFromDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)
		System.Int32 highPriorityCount = displayClass.highPriorityCount
		  = displayClass.
		this.highPriorityCount = highPriorityCount
		System.Single deltaTime = displayClass.deltaTime
		this.userActivityGrid = constant1
		this.deltaTime = deltaTime
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		  = displayClass.
		this. = constant1
		  = displayClass.
		this. = 
		this. = constant1
		Unity.Collections.NativeList`1<System.Int32> userList = displayClass.userList
		this.userList = userList
		Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry> list = displayClass.list
		this.list = list
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void WriteToDisplayClass(ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)
		System.Int32 highPriorityCount = this.highPriorityCount
		  = this.
		displayClass.highPriorityCount = highPriorityCount
		System.Single deltaTime = this.deltaTime
		displayClass.userActivityGrid = constant1
		displayClass.deltaTime = deltaTime
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		  = this.
		displayClass. = constant1
		  = this.
		displayClass. = 
		displayClass. = constant1
		Unity.Collections.NativeList`1<System.Int32> userList = this.userList
		displayClass.userList = userList
		Unity.Collections.NativeList`1<ProjectM.AiPrioritizationSystem/Entry> list = this.list
		displayClass.list = list
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.AiPrioritization_Data> runtime_aiPrioritizationData = runtimes.runtime_aiPrioritizationData
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.AiPrioritization_State aiPrioritization_State = .For(local5) //(Int32 i)

		    ProjectM.AiPrioritization_Data aiPrioritization_Data = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    ProjectM.Behaviours.BehaviourTreeState behaviourTreeState = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	System.Void ScheduleTimeInitialize(ProjectM.AiPrioritizationSystem componentSystem, ProjectM.AiPrioritizationSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AiPrioritizationSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization/ProjectM.RunWithoutJobSystem_00000079$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization <>c__DisplayClass_Prioritization = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.AiPrioritizationSystem/ProjectM.<>c__DisplayClass_Prioritization>()
		return


