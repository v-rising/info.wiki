Type: <>c__DisplayClass_Pull_PositionJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_Position& pullPosition, Unity.Transforms.Translation& translation)

		..ctor()
		  = translation.

		local5.WriteRegister<Unity.Mathematics.float3>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_Position pull_Position = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_PositionSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(Pull_PositionSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DE3$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob <>c__DisplayClass_Pull_PositionJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_PositionSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_PositionJob>()
		return


