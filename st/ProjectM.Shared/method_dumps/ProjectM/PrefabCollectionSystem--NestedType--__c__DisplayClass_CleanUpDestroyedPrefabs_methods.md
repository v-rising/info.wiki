Type: <>c__DisplayClass_CleanUpDestroyedPrefabs


	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	System.Void OriginalLambdaBody()

		Unity.Collections.NativeKeyValueArrays`2<TKey,TValue> keyValueArrays = .GetKeyValueArrays()
		Unity.Collections.NativeArray`1<TValue> values = keyValueArrays.Values

		if (keyValueArrays > 0)
		    Unity.Collections.NativeArray`1<TKey> local5 = keyValueArrays.Keys

		    System.Boolean boolean = .HasComponent()

		    if (boolean == False)

		        System.Boolean boolean2 = this.Remove()
		    endif
            

		    if (boolean == False)
		    endif
            
		    return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	System.Void ReadFromDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass119_0& displayClass)
		Unity.Entities.LookupCache m_Cache = displayClass.prefabGuidFromEntity.m_Cache
		this.prefabGuidHashToEntityMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> prefabGuidFromEntity = displayClass.prefabGuidFromEntity
		this.prefabGuidFromEntity = prefabGuidFromEntity
		this.prefabGuidFromEntity.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	System.Void WriteToDisplayClass(ProjectM.PrefabCollectionSystem/<>c__DisplayClass119_0& displayClass)
		Unity.Entities.LookupCache m_Cache = this.prefabGuidFromEntity.m_Cache
		displayClass.prefabGuidHashToEntityMap = constant1
		Unity.Entities.ComponentDataFromEntity`1<ProjectM.PrefabGUID> prefabGuidFromEntity = this.prefabGuidFromEntity
		displayClass.prefabGuidFromEntity = prefabGuidFromEntity
		displayClass.prefabGuidFromEntity.m_Cache = m_Cache
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	System.Void Execute()



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	System.Void ScheduleTimeInitialize(ProjectM.PrefabCollectionSystem componentSystem, ProjectM.PrefabCollectionSystem/<>c__DisplayClass119_0& displayClass)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass119_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	static System.Void RunWithoutJobSystem(System.Void* jobData)

		ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs/ProjectM.RunWithoutJobSystem_00000C0A$BurstDirectCall.Invoke(jobData) //(Void* jobData)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.PrefabCollectionSystem/ProjectM.<>c__DisplayClass_CleanUpDestroyedPrefabs
	static System.Void RunWithoutJobSystem$BurstManaged(System.Void* jobData)

		jobData.Execute()
		return


