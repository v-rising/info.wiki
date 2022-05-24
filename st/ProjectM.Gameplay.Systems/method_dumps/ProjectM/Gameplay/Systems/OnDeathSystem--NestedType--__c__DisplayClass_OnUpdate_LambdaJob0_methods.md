Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.DeathEvent& deathEvent)

		System.Boolean boolean = this.HasComponent<ProjectM.YieldXPOnDeath>()

		if (boolean != False)

		    System.Boolean boolean2 = this.HasComponent<ProjectM.UnitLevel>()

		    if (boolean2 != False)

		        .Add()
		    endif
            

		    System.Boolean boolean3 = this.HasComponent<ProjectM.YieldEssenceOnDeath>()

		    if (boolean3 == False)
                goto INSN_18069198D
            endif

		    .Add()

		    INSN_18069198D:

		    System.Boolean boolean4 = this.HasComponent<ProjectM.PlaySequenceOnDeath>()

		    if (boolean4 == False)
                goto INSN_1806919BA
            endif

		    .Add()

		    INSN_1806919BA:

		    System.Boolean boolean5 = this.HasComponent<ProjectM.DropTableOnDeath>()

		    if (boolean5 == False)
                goto INSN_180691A17
            endif

		    System.Boolean boolean6 = this.HasComponent<ProjectM.DropTableBuffer>()

		    if (boolean6 == False)
                goto INSN_180691A17
            endif

		    System.Boolean boolean7 = this.HasComponent<Unity.Transforms.Translation>()

		    if (boolean7 == False)
                goto INSN_180691A17
            endif

		    .Add()

		    INSN_180691A17:

		    System.Boolean boolean8 = this.HasComponent<ProjectM.InventoryOwner>()

		    if (boolean8 == False)
                goto INSN_180691A5C
            endif

		    System.Boolean boolean9 = this.HasComponent<Unity.Transforms.Translation>()

		    if (boolean9 == False)
                goto INSN_180691A5C
            endif

		    .Add()

		    INSN_180691A5C:

		    System.Boolean boolean10 = this.HasComponent<ProjectM.AnnounceCastleBreached>()

		    if (boolean10 == False)
                goto INSN_180691A89
            endif

		    .Add()

		    INSN_180691A89:
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> yieldXPOnDeathEntities = displayClass.yieldXPOnDeathEntities
		this.entityManager = constant1
		this.yieldXPOnDeathEntities = yieldXPOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> yieldEssenceOnDeathEntities = displayClass.yieldEssenceOnDeathEntities
		this.yieldEssenceOnDeathEntities = yieldEssenceOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> playSequenceOnDeathEntities = displayClass.playSequenceOnDeathEntities
		this.playSequenceOnDeathEntities = playSequenceOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> createDropTableItemsOnDeathEntities = displayClass.createDropTableItemsOnDeathEntities
		this.createDropTableItemsOnDeathEntities = createDropTableItemsOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> dropInventoryOnDeathEntities = displayClass.dropInventoryOnDeathEntities
		this.dropInventoryOnDeathEntities = dropInventoryOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> castleWallsEntities = displayClass.castleWallsEntities
		this.castleWallsEntities = castleWallsEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass16_0& displayClass)
		Unity.Collections.NativeList`1<Unity.Entities.Entity> yieldXPOnDeathEntities = this.yieldXPOnDeathEntities
		displayClass.entityManager = constant1
		displayClass.yieldXPOnDeathEntities = yieldXPOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> yieldEssenceOnDeathEntities = this.yieldEssenceOnDeathEntities
		displayClass.yieldEssenceOnDeathEntities = yieldEssenceOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> playSequenceOnDeathEntities = this.playSequenceOnDeathEntities
		displayClass.playSequenceOnDeathEntities = playSequenceOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> createDropTableItemsOnDeathEntities = this.createDropTableItemsOnDeathEntities
		displayClass.createDropTableItemsOnDeathEntities = createDropTableItemsOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> dropInventoryOnDeathEntities = this.dropInventoryOnDeathEntities
		displayClass.dropInventoryOnDeathEntities = dropInventoryOnDeathEntities
		Unity.Collections.NativeList`1<Unity.Entities.Entity> castleWallsEntities = this.castleWallsEntities
		displayClass.castleWallsEntities = castleWallsEntities
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0

		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod(chunk, chunkIndex, firstEntityIndex) //(ArchetypeChunk& p0, Int32 p1, Int32 p2)
		this._runtimes = runtimes

		this.IterateEntities(chunk, runtimes) //(ArchetypeChunk& chunk, Runtimes& runtimes)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.DeathEvent deathEvent = runtimes.For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.Gameplay.Systems.OnDeathSystem componentSystem, ProjectM.Gameplay.Systems.OnDeathSystem/<>c__DisplayClass16_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(OnDeathSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass16_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0/ProjectM.Gameplay.Systems.RunWithoutJobSystem_0000157B$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.Gameplay.Systems.OnDeathSystem/ProjectM.Gameplay.Systems.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


