Type: <>c__DisplayClass_TryFindBuildMenu_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.BuildMenu menu)
		 += 136
		//UNKNOWN CLASS OFFSET READ HERE

		Unity.Entities.EntityManager entityManager = .EntityManager
		ulong local5 = 0

		local5.InitializeTooltip()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0 displayClass)
		ProjectM.UI.BuildMenuMapper <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0 displayClass)
		displayClass.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		if (constant1 == 0)
		endif
        

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count <= 0)
            goto INSN_18059F73E
        endif

		Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		ProjectM.UI.BuildMenu buildMenu = .For(local5) //(Int32 i)

		this.OriginalLambdaBody()
		local5 += 1

		INSN_18059F73E:
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.BuildMenuMapper componentSystem, ProjectM.UI.BuildMenuMapper/<>c__DisplayClass54_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(BuildMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass54_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0 <>c__DisplayClass_TryFindBuildMenu_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.BuildMenuMapper/ProjectM.UI.<>c__DisplayClass_TryFindBuildMenu_LambdaJob0>()
		return


