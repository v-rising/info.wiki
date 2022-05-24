Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Prisonstation& prison, Unity.Entities.DynamicBuffer`1<ProjectM.QueuedWorkstationCraftAction>& queuedActions, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation)
		ulong local6 = 0

		System.Int32 length = .Length

		if (length > 0)
		    ulong local9 = 0

		    T item = .Item
		      = .

		    if ( == local6)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = this.TryGetValue(isEmpty, local9) //(TKey key, TValue& item)

		            if (boolean != False)
		                EntityCommandBufferSafe commandBuffer = this.commandBuffer
		                  = boolean.

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            System.Boolean isEmpty2 = .IsEmpty

		            if (isEmpty2 != False)
                        goto INSN_184713D51
                    endif
		            EntityCommandBufferSafe commandBuffer2 = this.commandBuffer

		            ProjectM.Shared.DestroyUtility.Destroy()
		        else

		            System.Boolean isEmpty3 = .IsEmpty

		            if (isEmpty3 != False)

		                [instruction error - managed method being called is null]

		                System.Boolean boolean2 = this.TryGetValue()

		                if (boolean2 != False)
		                      = boolean2.

		                    ProjectM.SequenceState sequenceState2 = ProjectM.SequenceUtility.PlaySequence()
		                endif
                        

		                System.Boolean isEmpty4 = .IsEmpty

		                if (isEmpty4 != False)
                            goto INSN_184713D51
                        endif
		                EntityCommandBufferSafe commandBuffer3 = this.commandBuffer

		                ProjectM.Shared.DestroyUtility.Destroy()
		                ulong local43 = 0
		            endif
                    

		            .SetComponent<ProjectM.Prisonstation>()
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ActivePrisonSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ActivePrisonSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_DynamicBuffer`1/Runtime<ProjectM.QueuedWorkstationCraftAction> runtime_queuedActions = runtimes.runtime_queuedActions
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Prisonstation prisonstation = .For(local5) //(Int32 i)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ActivePrisonSequenceSystem componentSystem, ProjectM.ActivePrisonSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ActivePrisonSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001628$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ActivePrisonSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


