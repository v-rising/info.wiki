Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UnitSpawnerstation& unitSpawnerstation, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		  = unitSpawnerstation.
		ulong local5 = 0

		if (unitSpawnerstation.IsWorking == local5)

		    System.Boolean isEmpty = .IsEmpty

		    if (isEmpty != False)

		        [instruction error - managed method being called is null]

		        System.Boolean boolean = this.TryGetValue()

		        if (boolean != False)
		              = translation.
		            EntityCommandBufferSafe commandBuffer = this.commandBuffer

		            ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		        endif
                

		        System.Boolean isEmpty2 = .IsEmpty

		        if (isEmpty2 != False)
                    goto INSN_1847167B2
                endif
		        EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		        ProjectM.Shared.DestroyUtility.Destroy()
		    else

		        System.Boolean isEmpty3 = .IsEmpty

		        if (isEmpty3 != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean2 = this.TryGetValue()

		            if (boolean2 != False)
		                  = translation.
		                EntityCommandBufferSafe commandBuffer3 = this.commandBuffer

		                ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            System.Boolean isEmpty4 = .IsEmpty

		            if (isEmpty4 != False)
                        goto INSN_1847167B2
                    endif
		            EntityCommandBufferSafe commandBuffer4 = this.commandBuffer
		            ulong local39 = 0

		            ProjectM.Shared.DestroyUtility.Destroy()
		            ulong local40 = 0
		        endif
                

		        .SetComponent<ProjectM.UnitSpawnerstation>(entity, local39) //(Entity e, T component)
		        return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ActiveUnitSpawnerstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ActiveUnitSpawnerstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UnitSpawnerstation unitSpawnerstation = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    .OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ActiveUnitSpawnerstationSequenceSystem componentSystem, ProjectM.ActiveUnitSpawnerstationSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ActiveUnitSpawnerstationSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ActiveUnitSpawnerstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


