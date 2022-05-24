Type: <>c__DisplayClass_RegisterRecipes_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.RecipeData& recipeData, ProjectM.RegisterPrefabEvent& registerEvent)

		this.set_Item()

		.set_Item()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)
		this.originalRecipeDurations = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = displayClass.recipeHashLookupMap
		this.recipeHashLookupMap = recipeHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)
		displayClass.originalRecipeDurations = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.RecipeData> recipeHashLookupMap = this.recipeHashLookupMap
		displayClass.recipeHashLookupMap = recipeHashLookupMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RecipeData recipeData = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterPrefabEvent registerPrefabEvent = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass63_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0/ProjectM.RunWithoutJobSystem_00000B31$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0 <>c__DisplayClass_RegisterRecipes_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob0>()
		return


