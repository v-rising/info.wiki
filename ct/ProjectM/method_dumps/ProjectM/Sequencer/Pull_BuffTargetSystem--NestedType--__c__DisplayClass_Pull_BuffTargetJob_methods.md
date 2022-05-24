Type: <>c__DisplayClass_Pull_BuffTargetJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_BuffTarget& pullInput)

		..ctor()

		Unity.Entities.Entity entity = local4.ReadRegister<Unity.Entities.Entity>()

		System.Boolean boolean = this.HasComponent(entity) //(Entity entity)

		if (boolean != False)

		    T item = .Item

		    local4.WriteRegister<Unity.Entities.Entity>()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_BuffTarget pull_BuffTarget = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_BuffTargetSystem componentSystem)

		.ScheduleTimeInitialize(componentSystem) //(Pull_BuffTargetSystem componentSystem)

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Buff> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.Buff>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Buff_0 = constant10
		this. = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DBB$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob <>c__DisplayClass_Pull_BuffTargetJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_BuffTargetSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_BuffTargetJob>()
		return


