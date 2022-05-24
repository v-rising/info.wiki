Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Bonfire& bonfire, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)

		System.Boolean isEmpty = .IsEmpty

		if (constant6 == 0)

		    if (isEmpty == False)
		          = bonfire.

		        ProjectM.Shared.DestroyUtility.Destroy()
		    else

		        if (isEmpty != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = this.TryGetValue()

		            if (boolean != False)
		                  = translation.
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            .SetComponent<ProjectM.Bonfire>()
		        endif
                
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.BonfireSystem_Client/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.BonfireSystem_Client/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Bonfire bonfire = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.BonfireSystem_Client componentSystem, ProjectM.BonfireSystem_Client/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BonfireSystem_Client componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00000312$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.BonfireSystem_Client/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


