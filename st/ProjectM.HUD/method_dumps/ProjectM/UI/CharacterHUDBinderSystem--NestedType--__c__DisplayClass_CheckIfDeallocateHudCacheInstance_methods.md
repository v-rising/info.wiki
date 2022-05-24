Type: <>c__DisplayClass_CheckIfDeallocateHudCacheInstance


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void OriginalLambdaBody(Unity.Entities.Entity entity, ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance& hudInstance)
		Unity.Collections.NativeArray`1<System.Int32> existingPrefabCount = this.existingPrefabCount

		if (hudInstance > constant6)

		    if (hudInstance.Free != False)

		        .Add()
		        return
		    endif
            
		    existingPrefabCount.m_Buffer = constant13
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void ReadFromDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass19_0& displayClass)
		this.newPrefabCount = constant1
		Unity.Collections.NativeArray`1<System.Int32> existingPrefabCount = displayClass.existingPrefabCount
		this.existingPrefabCount = existingPrefabCount
		Unity.Collections.NativeList`1<Unity.Entities.Entity> toDestroy = displayClass.toDestroy
		this.toDestroy = toDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void WriteToDisplayClass(ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass19_0& displayClass)
		displayClass.newPrefabCount = constant1
		Unity.Collections.NativeArray`1<System.Int32> existingPrefabCount = this.existingPrefabCount
		displayClass.existingPrefabCount = existingPrefabCount
		Unity.Collections.NativeList`1<Unity.Entities.Entity> toDestroy = this.toDestroy
		displayClass.toDestroy = toDestroy
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.CharacterHUDBinderSystem/HUDCacheInstance hUDCacheInstance = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	System.Void ScheduleTimeInitialize(ProjectM.UI.CharacterHUDBinderSystem componentSystem, ProjectM.UI.CharacterHUDBinderSystem/<>c__DisplayClass19_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(CharacterHUDBinderSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass19_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance/ProjectM.UI.RunWithoutJobSystem_000003B9$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance <>c__DisplayClass_CheckIfDeallocateHudCacheInstance = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.CharacterHUDBinderSystem/ProjectM.UI.<>c__DisplayClass_CheckIfDeallocateHudCacheInstance>()
		return


