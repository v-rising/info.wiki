Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ResearchStation& researchStation, ProjectM.HaveUnlocksInStation& haveUnlocksInStation, Unity.Transforms.Translation& translation, Unity.Transforms.Rotation& rotation, ProjectM.EditableTileModel& tileModel)
		ulong local8 = 0

		if (constant6 != local8)

		    if ( == local8)

		        System.Boolean isEmpty = .IsEmpty

		        if (isEmpty != False)

		            [instruction error - managed method being called is null]

		            System.Boolean boolean = this.TryGetValue()

		            if (boolean != False)
		                  = boolean.

		                ProjectM.SequenceState sequenceState = ProjectM.SequenceUtility.PlaySequence()
		            endif
                    

		            System.Boolean isEmpty2 = .IsEmpty

		            if (isEmpty2 != False)
                        goto INSN_18471392A
                    endif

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
                            goto INSN_18471392A
                        endif
		                ulong local37 = 0

		                ProjectM.Shared.DestroyUtility.Destroy()
		                ulong local38 = 0
		            endif
                    

		            .SetComponent<ProjectM.ResearchStation>(entity, local37) //(Entity e, T component)
		            return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.ActiveResearchstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		this.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.ActiveResearchstationSequenceSystem/<>c__DisplayClass2_0& displayClass)
		displayClass.prefabMap = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<ProjectM.HaveUnlocksInStation> runtime_haveUnlocksInStation = runtimes.runtime_haveUnlocksInStation
		Unity.Entities.CodeGeneratedJobForEach.LambdaParameterValueProvider_IComponentData`1/Runtime<Unity.Transforms.Rotation> runtime_rotation = runtimes.runtime_rotation
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ResearchStation researchStation = .For(local5) //(Int32 i)

		    ProjectM.HaveUnlocksInStation haveUnlocksInStation = .For(local5) //(Int32 i)

		    Unity.Transforms.Translation translation = .For(local5) //(Int32 i)

		    Unity.Transforms.Rotation rotation = .For(local5) //(Int32 i)

		    ProjectM.EditableTileModel editableTileModel = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.ActiveResearchstationSequenceSystem componentSystem, ProjectM.ActiveResearchstationSequenceSystem/<>c__DisplayClass2_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ActiveResearchstationSequenceSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass2_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.RunWithoutJobSystem_00001726$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.ActiveResearchstationSequenceSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


