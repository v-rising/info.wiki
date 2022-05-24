Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Refinementstation& refinementStation, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local5 = 0

		if (refinementStation.Active != local5)

		    [instruction error - managed method being called is null]

		    if ( == 0)

		        if (refinementStation.Status == local5)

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
                            goto INSN_184716527
                        endif
		                EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		                ProjectM.Shared.DestroyUtility.Destroy()
		            else

		                System.Boolean isEmpty3 = .IsEmpty

		                if (isEmpty3 != False)

		                    [instruction error - managed method being called is null]

		                    System.Boolean boolean2 = this.TryGetValue(isEmpty3, local5) //(TKey key, TValue& item)

		                    if (boolean2 != False)
		                          = translation.
		                        EntityCommandBufferSafe commandBuffer3 = this.commandBuffer

		                        ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		                    endif
                            

		                    System.Boolean isEmpty4 = .IsEmpty

		                    if (isEmpty4 != False)
                                goto INSN_184716527
                            endif
		                    EntityCommandBufferSafe commandBuffer4 = this.commandBuffer
		                    ulong local43 = 0

		                    ProjectM.Shared.DestroyUtility.Destroy()
		                    ulong local44 = 0
		                endif
                        

		                .SetComponent<ProjectM.Refinementstation>(entity, local43) //(Entity e, T component)
		                return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ActiveRefinementSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ActiveRefinementSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Translation> runtime_translation = runtimes.runtime_translation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Refinementstation refinementstation = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ActiveRefinementSequenceSystem componentSystem, ProjectM.ActiveRefinementSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ActiveRefinementSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001704$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ActiveRefinementSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


