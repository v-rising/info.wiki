Type: <>c__DisplayClass_Pull_RotationJob


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<Stunlock.Sequencer.BlackboardElement> blackboardData, ProjectM.Sequencer.Pull_Rotation& pullRotation, Unity.Transforms.Rotation& rotation)

		..ctor()

		local5.WriteRegister<Unity.Mathematics.quaternion>()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    ProjectM.Sequencer.Pull_Rotation pull_Rotation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.Pull_RotationSystem componentSystem)

		this.ScheduleTimeInitialize(componentSystem) //(Pull_RotationSystem componentSystem)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob/ProjectM.Sequencer.RunWithoutJobSystem_00001DF1$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob <>c__DisplayClass_Pull_RotationJob = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.Pull_RotationSystem/ProjectM.Sequencer.<>c__DisplayClass_Pull_RotationJob>()
		return


