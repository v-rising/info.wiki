Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.ShowOnBuffBar& showOnBuffBar, ProjectM.Buff& buff)

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = EntityManagerExtensions.TryGetComponentData<ProjectM.Age>()

		if (boolean != False)
		endif
        

		[instruction error - managed method being called is null]

		if (boolean == False)
            goto INSN_181A05045
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean2 = .HasComponent<ProjectM.ShowOnBuffBarData>(entity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181A05045
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		ProjectM.ShowOnBuffBarData componentData = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.ShowOnBuffBarData>(entityManager3, entity) //(EntityManager manager, Entity entity)

		if (componentData.UseParentNameAndDescription == False)
            goto INSN_181A04F63
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.AbilityOwner>()

		if (boolean3 == False)
            goto INSN_181A04F63
        endif

		System.Boolean boolean4 = entityManager4.TryGetSyncedEntity(entity) //(Entity& entity)

		if (boolean4 == False)
            goto INSN_181A04F63
        endif
		ulong local23 = 0

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		System.Boolean boolean5 = .HasComponent<ProjectM.AbilityTooltipData>(local23) //(Entity entity)

		if (boolean5 == False)
            goto INSN_181A04F63
        endif
		ulong local26 = 0

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		ProjectM.AbilityTooltipData componentData2 = Unity.Entities.EntityManagerManagedComponentExtensions.GetComponentData<ProjectM.AbilityTooltipData>(entityManager6, local26) //(EntityManager manager, Entity entity)

		INSN_181A04F63:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		ProjectM.PrefabGUID componentData3 = .GetComponentData<ProjectM.PrefabGUID>(entity) //(Entity entity)

		Unity.Entities.EntityManager entityManager8 = .EntityManager

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.LifeTime>()

		if (boolean6 == False)
            goto INSN_181A05004
        endif

		if (showOnBuffBar.DisplayLifetime == False)
            goto INSN_181A05004
        endif

		INSN_181A05004:

		if (showOnBuffBar.IsDebuff != False)
            goto INSN_181A0506A
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		entityManager8.Add(entity) //(T item)

		INSN_181A05045:
		return

		INSN_181A0506A:
		//UNKNOWN CLASS OFFSET READ HERE
		endwhile
    
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuffBarParentSystem/<>c__DisplayClass4_0& displayClass)
		this.<>4__this = constant1
		Unity.Entities.Entity localPlayer = displayClass.localPlayer
		this.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuffBarParentSystem/<>c__DisplayClass4_0& displayClass)
		displayClass.<>4__this = constant1
		Unity.Entities.Entity localPlayer = this.localPlayer
		displayClass.localPlayer = localPlayer
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.ShowOnBuffBar showOnBuffBar = .For(local5) //(Int32 i)

		    ProjectM.Buff buff = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuffBarParentSystem componentSystem, ProjectM.UI.BuffBarParentSystem/<>c__DisplayClass4_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuffBarParentSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass4_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuffBarParentSystem/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


