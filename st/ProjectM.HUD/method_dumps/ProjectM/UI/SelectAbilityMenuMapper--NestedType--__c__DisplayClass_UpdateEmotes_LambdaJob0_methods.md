Type: <>c__DisplayClass_UpdateEmotes_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void OriginalLambdaBody(ProjectM.VBloodEmoteData& vBloodData, ProjectM.PrefabGUID& prefabGuid)
		ulong local3 = 0
		ulong local5 = 0

		ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry

		System.Boolean boolean = .TryGet<ProjectM.ManagedAbilityGroupData>()

		if (boolean != False)

		    if (constant14 != 0x6169F957)
		          = boolean.
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		        ProjectM.UI.SelectEmoteTab _SelectEmoteTab = <>4__this._SelectEmoteTab

		        [instruction error - managed method being called is null]
		        ulong local14 = 0
		        ulong local15 = 0
		        ulong local16 = 0
		        ProjectM.UI.SelectAbilityMenuMapper <>4__this2 = this.<>4__this
		        System.Collections.Generic.List`1<ProjectM.UI.VBloodEmoteEntry/Data> _BasicEmotesCache = <>4__this2._BasicEmotesCache

		        _BasicEmotesCache.Add(local16) //(T item)
		    endif
            
		    return
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0 displayClass)
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = displayClass.<>4__this
		this.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0 displayClass)
		displayClass.gameDataSystem = constant1
		ProjectM.UI.SelectAbilityMenuMapper <>4__this = this.<>4__this
		displayClass.<>4__this = <>4__this
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.VBloodEmoteData vBloodEmoteData = runtimes.For(local5) //(Int32 i)

		    ProjectM.PrefabGUID prefabGUID = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.SelectAbilityMenuMapper componentSystem, ProjectM.UI.SelectAbilityMenuMapper/<>c__DisplayClass26_0 displayClass)

		.ScheduleTimeInitialize(componentSystem) //(SelectAbilityMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass26_0 displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0 <>c__DisplayClass_UpdateEmotes_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.SelectAbilityMenuMapper/ProjectM.UI.<>c__DisplayClass_UpdateEmotes_LambdaJob0>()
		return


