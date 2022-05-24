Type: <>c__DisplayClass_Pull_EntityJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement>& blackboardData, ProjectM.Sequencer.Pull_Entity& pull, Stunlock.Sequencer.SequenceInstance& sequenceInstance)

		..ctor()

		local5.WriteRegister<Unity.Entities.Entity>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_Entity pull_Entity = .For(local5) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_EntitySystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(Pull_EntitySystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DC9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob <>c__DisplayClass_Pull_EntityJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_EntitySystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_EntityJob>()
		return


