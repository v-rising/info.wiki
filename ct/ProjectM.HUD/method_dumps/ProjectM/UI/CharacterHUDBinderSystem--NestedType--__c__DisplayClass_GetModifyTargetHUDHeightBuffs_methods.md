Type: <>c__DisplayClass_GetModifyTargetHUDHeightBuffs


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void OriginalLambdaBody(ProjectM.Buff& buff, ProjectM.ModifyTargetHUDHeight& modifyTargetHUDHeight)

		this.Add()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)
		Unity.Collections.NativeList`1<ProjectM.UI.CharacterHUDBinderSystem/EntityWithModifiableHud> entitiesWithModifiableHud = displayClass.entitiesWithModifiableHud
		this.entitiesWithModifiableHud = entitiesWithModifiableHud
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)
		displayClass.entitiesWithModifiableHud = constant1
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.Buff buff = runtimes.For(local5) //(Int32 i)

		    ProjectM.ModifyTargetHUDHeight modifyTargetHUDHeight = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDBinderSystem componentSystem, ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass17_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass17_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs/ProjectM.UI.RunWithoutJobSystem_0000039E$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs <>c__DisplayClass_GetModifyTargetHUDHeightBuffs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_GetModifyTargetHUDHeightBuffs>()
		return


