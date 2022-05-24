Type: <>c__DisplayClass_RegisterRecipes_LambdaJob1


	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void OriginalLambdaBody(Unity.Entities.DynamicBuffer`1<ProjectM.RefinementstationRecipesBuffer>& rRecipes)
		ulong local2 = 0

		System.Int32 length = .Length

		if (length > 0)

		    ProjectM.RefinementstationRecipesBuffer item = .Item
		    ProjectM.PrefabGUID local7 = item.RecipeGuid

		    System.Boolean boolean = this.Add(local7) //(T item)
		    local2 += 1

		    System.Int32 length2 = .Length
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void ReadFromDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)
		Unity.Collections.NativeHashSet`1<ProjectM.PrefabGUID> refinementstationRecipes = displayClass.refinementstationRecipes
		this.refinementstationRecipes = refinementstationRecipes
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void WriteToDisplayClass(ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)
		displayClass.refinementstationRecipes = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.DynamicBuffer`1<T> dynamicBuffer = .For()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	System.Void ScheduleTimeInitialize(ProjectM.GameDataSystem componentSystem, ProjectM.GameDataSystem/<>c__DisplayClass63_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(GameDataSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass63_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1/ProjectM.RunWithoutJobSystem_00000B3A$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1 <>c__DisplayClass_RegisterRecipes_LambdaJob1 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.GameDataSystem/ProjectM.<>c__DisplayClass_RegisterRecipes_LambdaJob1>()
		return


