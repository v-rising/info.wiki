Type: <>c__DisplayClass_RegisterPrefabs


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void OriginalLambdaBody(ProjectM.RegisterPrefabEvent& registerEvent, ProjectM.RegisterPrefab& registerPrefab)
		ulong local3 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if ("Entity with PrefabGUID {0}, Name {1} was Entity.Null, which is not allowed. We should have cleaned this out beforehand for any stripped entities." == 0)

		    System.Boolean boolean = .HasComponent()

		    if (boolean != False)

		        if (registerPrefab.IsSpawnable != False)
		              = registerPrefab.

		            this.set_Item()
		              = registerPrefab.

		            .set_Item()
		        endif
                
		          = registerPrefab.

		        .set_Item()
		          = registerPrefab.

		        .set_Item()

		        .set_Item()

		        .set_Item()
		    else
		          = registerPrefab.

		        System.String string = System.String.Format()

		        UnityEngine.Debug.LogError(string) //(Object message)
		    else
		          = registerPrefab.

		        System.String string2 = System.String.Format()

		        UnityEngine.Debug.LogWarning(string2) //(Object message)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void ReadFromDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass120_0& displayClass)
		Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID> spawnablePrefabNameToGuidMap = displayClass.spawnablePrefabNameToGuidMap
		this.spawnablePrefabNameToGuidMap = spawnablePrefabNameToGuidMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> spawnablePrefabGuidHashToGuidMap = displayClass.spawnablePrefabGuidHashToGuidMap
		this.spawnablePrefabGuidHashToGuidMap = spawnablePrefabGuidHashToGuidMap
		Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID> prefabNameToGuidMap = displayClass.prefabNameToGuidMap
		this.prefabNameToGuidMap = prefabNameToGuidMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> prefabGuidHashToNameMap = displayClass.prefabGuidHashToNameMap
		this.prefabGuidHashToNameMap = prefabGuidHashToNameMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.AssetGuid> prefabGuidHashToGuidMap = displayClass.prefabGuidHashToGuidMap
		this.prefabGuidHashToGuidMap = prefabGuidHashToGuidMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidHashToEntityMap = displayClass.prefabGuidHashToEntityMap
		this.prefabGuidHashToEntityMap = prefabGuidHashToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void WriteToDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass120_0& displayClass)
		displayClass.spawnablePrefabNameToGuidMap = constant1
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> spawnablePrefabGuidHashToGuidMap = this.spawnablePrefabGuidHashToGuidMap
		displayClass.spawnablePrefabGuidHashToGuidMap = spawnablePrefabGuidHashToGuidMap
		Unity.Collections.NativeHashMap`2<Unity.Collections.FixedString128,ProjectM.PrefabGUID> prefabNameToGuidMap = this.prefabNameToGuidMap
		displayClass.prefabNameToGuidMap = prefabNameToGuidMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Collections.FixedString128> prefabGuidHashToNameMap = this.prefabGuidHashToNameMap
		displayClass.prefabGuidHashToNameMap = prefabGuidHashToNameMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.AssetGuid> prefabGuidHashToGuidMap = this.prefabGuidHashToGuidMap
		displayClass.prefabGuidHashToGuidMap = prefabGuidHashToGuidMap
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,Unity.Entities.Entity> prefabGuidHashToEntityMap = this.prefabGuidHashToEntityMap
		displayClass.prefabGuidHashToEntityMap = prefabGuidHashToEntityMap
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		ulong local4 = 0
		firstEntityIndex = chunkIndex

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs/LambdaParameterValueProviders/Runtimes runtimes = .PrepareToExecuteOnEntitiesInMethod()
		this._runtimes = local4

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    ProjectM.RegisterPrefabEvent registerPrefabEvent = runtimes.For(local5) //(Int32 i)

		    ProjectM.RegisterPrefab registerPrefab = .For(local5) //(Int32 i)
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	System.Void ScheduleTimeInitialize(ProjectM.PrefabCollectionSystem componentSystem, ProjectM.PrefabCollectionSystem/<>c__DisplayClass120_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(PrefabCollectionSystem componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass120_0& displayClass)

		Unity.Entities.ComponentDataFromEntity`1<Unity.Entities.Prefab> componentDataFromEntity = .GetComponentDataFromEntity<Unity.Entities.Prefab>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity.m_Cache
		this._ComponentDataFromEntity_Prefab_0 = constant10
		this._ComponentDataFromEntity_Prefab_0.m_Cache = m_Cache
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs/ProjectM.RunWithoutJobSystem_00000C11$BurstDirectCall.Invoke(archetypeChunkIterator, jobData) //(ArchetypeChunkIterator* archetypeChunkIterator, Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs
	static System.Void RunWithoutJobSystem$BurstManaged(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		if (constant1 == 0)
		endif
        

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs <>c__DisplayClass_RegisterPrefabs = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_RegisterPrefabs>()
		return


