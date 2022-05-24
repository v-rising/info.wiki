Type: <>c__DisplayClass_OnUpdate_LambdaJob2


	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.Network.ClaimVBloodEvent& claimVBloodEvent, ProjectM.Network.FromCharacter& fromCharacter)

		if (constant1 == 0)
		endif
        
		ulong local4 = 0

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = ProjectM.ProgressionUtility.TryGetProgressionEntity()

		if (boolean == False)
            goto INSN_181A2445C
        endif

		Unity.Entities.EntityManager entityManager2 = .EntityManager

		System.Boolean boolean2 = ProjectM.ProgressionUtility.HasUnlockedProgression()

		if (boolean2 != False)
            goto INSN_181A2445C
        endif

		Unity.Entities.EntityManager entityManager3 = .EntityManager

		System.Boolean boolean3 = EntityManagerExtensions.TryGetBuffer<ProjectM.UnlockedVBlood>()

		if (boolean3 == False)
            goto INSN_181A2445C
        endif

		System.Int32 length = .Length

		ProjectM.UnlockedVBlood item = .Item
		ProjectM.PrefabGUID local20 = item.VBlood

		[instruction error - managed method being called is null]

		if (item == 0)
            goto INSN_181A24457
        endif

		.RemoveAtSwapBack(length) //(Int32 index)

		INSN_181A24457:

		INSN_181A2445C:
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ReadFromDisplayClass(ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)
		this.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void WriteToDisplayClass(ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)
		displayClass.<>4__this = constant1



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.Network.ClaimVBloodEvent claimVBloodEvent = .For(local5) //(Int32 i)

		    ProjectM.Network.FromCharacter fromCharacter = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	System.Void ScheduleTimeInitialize(ProjectM.VBloodSystem componentSystem, ProjectM.VBloodSystem/<>c__DisplayClass7_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(VBloodSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass7_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2 <>c__DisplayClass_OnUpdate_LambdaJob2 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.VBloodSystem/ProjectM.<>c__DisplayClass_OnUpdate_LambdaJob2>()
		return


