Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ProgressAchievementEvent& progressAchievementEvent)
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.AchievementOwner>()

		if (boolean != False)
		    ulong local9 = 0

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    System.Boolean boolean2 = .HasComponent<ProjectM.AchievementInProgressElement>(local9) //(Entity entity)

		    if (boolean2 != False)

		        Unity.Entities.DynamicBuffer`1<T> item = .Item

		        System.Int32 length = .Length

		        if (length > 0)

		            ProjectM.AchievementInProgressElement item2 = .Item
		            ProjectM.PrefabGUID local16 = item2.AchievementPrefabGuid

		            [instruction error - managed method being called is null]

		            if (item2 != 0)
                        goto INSN_184701F5B
                    endif
		            local4 += 1

		            System.Int32 length2 = local16.Length
		        endif
                

		        System.Int32 int32 = .Add()

		        .DestroyEntity(entity) //(Entity e)
		    endif
            
		    return

		    INSN_184701F5B:

		    entityManager.set_Item(local4, progressAchievementEvent) //(Int32 index, T value)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.CompleteAchievementSystem/<>c__DisplayClass0_0& displayClass)
		this.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = displayClass.commandBuffer
		this.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.CompleteAchievementSystem/<>c__DisplayClass0_0& displayClass)
		displayClass.<>4__this = constant1
		EntityCommandBufferSafe commandBuffer = this.commandBuffer
		displayClass.commandBuffer = commandBuffer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ProgressAchievementEvent progressAchievementEvent = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.CompleteAchievementSystem componentSystem, ProjectM.CompleteAchievementSystem/<>c__DisplayClass0_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CompleteAchievementSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass0_0& displayClass)

		Unity.Entities.BufferFromEntity`1<ProjectM.AchievementInProgressElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.AchievementInProgressElement>()
		  = bufferFromEntity.
		this._BufferFromEntity_AchievementInProgressElement_0 = constant9
		this. = 
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.CompleteAchievementSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


