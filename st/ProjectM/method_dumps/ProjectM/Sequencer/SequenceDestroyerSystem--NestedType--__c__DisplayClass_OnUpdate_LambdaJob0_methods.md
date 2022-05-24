Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, Stunlock.Sequencer.SequenceInstance& sequenceInstance)

		if (sequenceInstance.ShouldDestroy != False)

		    if (sequenceInstance.DestroyThisFrame == False)
		        sequenceInstance.DestroyThisFrame = True
		        return
		    endif
            

		    ProjectM.Shared.DestroyUtility.Destroy()
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Sequencer.SequenceDestroyerSystem/<>c__DisplayClass0_0& displayClass)
		this.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Sequencer.SequenceDestroyerSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.destroyCommandBuffer = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    Stunlock.Sequencer.SequenceInstance sequenceInstance = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Sequencer.SequenceDestroyerSystem componentSystem, ProjectM.Sequencer.SequenceDestroyerSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SequenceDestroyerSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Sequencer.RunWithoutJobSystem_00001E0C$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Sequencer.SequenceDestroyerSystem/ProjectM.Sequencer.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


