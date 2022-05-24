Type: <>c__DisplayClass_InitializeVBloodSources


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.VBloodConsumeSource& src)
		StunLocalization.LocalizationKey questFlavorTextOverride = src.QuestFlavorTextOverride
		ulong local4 = 0
		ProjectM.JournalCategoryType journalCategory = src.JournalCategory

		System.Boolean boolean = .Add()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void ReadFromDisplayClass(ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 displayClass)
		System.Collections.Generic.HashSet`1<ProjectM.VBloodClientDataTesting> allVBloods = displayClass.allVBloods
		this.allVBloods = allVBloods
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void WriteToDisplayClass(ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 displayClass)
		displayClass.allVBloods = constant1
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.VBloodConsumeSource vBloodConsumeSource = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	System.Void ScheduleTimeInitialize(ProjectM.UI.AchievementsSystem componentSystem, ProjectM.UI.AchievementsSystem/<>c__DisplayClass12_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(AchievementsSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass12_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources <>c__DisplayClass_InitializeVBloodSources = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.AchievementsSystem/ProjectM.UI.<>c__DisplayClass_InitializeVBloodSources>()
		return


