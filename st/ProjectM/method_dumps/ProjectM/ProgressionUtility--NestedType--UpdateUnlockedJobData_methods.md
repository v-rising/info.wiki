Type: UpdateUnlockedJobData


	Generated Pseudocode:

	Declaring Type: ProjectM.ProgressionUtility/UpdateUnlockedJobData
	static ProjectM.ProgressionUtility/UpdateUnlockedJobData Create(Unity.Entities.ComponentSystemBase system, ProjectM.PrefabCollectionSystem prefabCollectionSystem, ProjectM.ProgressionDependencySystem progressionDependencySystem)
		  = progressionDependencySystem.

		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookRecipeElement> bufferFromEntity = .GetBufferFromEntity<ProjectM.ProgressionBookRecipeElement>()
		  = bufferFromEntity.

		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookBlueprintElement> bufferFromEntity2 = .GetBufferFromEntity<ProjectM.ProgressionBookBlueprintElement>()
		  = bufferFromEntity2.

		Unity.Entities.BufferFromEntity`1<ProjectM.ProgressionBookShapeshiftElement> bufferFromEntity3 = .GetBufferFromEntity<ProjectM.ProgressionBookShapeshiftElement>()
		  = bufferFromEntity3.

		Unity.Entities.BufferFromEntity`1<ProjectM.TechUnlockRecipeBuffer> bufferFromEntity4 = .GetBufferFromEntity<ProjectM.TechUnlockRecipeBuffer>()
		  = bufferFromEntity4.

		Unity.Entities.BufferFromEntity`1<ProjectM.TechUnlockBlueprintBuffer> bufferFromEntity5 = .GetBufferFromEntity<ProjectM.TechUnlockBlueprintBuffer>()
		  = bufferFromEntity5.

		Unity.Entities.BufferFromEntity`1<ProjectM.TechUnlockAbilityBuffer> bufferFromEntity6 = .GetBufferFromEntity<ProjectM.TechUnlockAbilityBuffer>()
		  = bufferFromEntity6.

		Unity.Entities.BufferFromEntity`1<ProjectM.TechUnlockPassiveBuffer> bufferFromEntity7 = .GetBufferFromEntity<ProjectM.TechUnlockPassiveBuffer>()
		  = bufferFromEntity7.

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedRecipeElement> bufferFromEntity8 = .GetBufferFromEntity<ProjectM.UnlockedRecipeElement>()
		  = bufferFromEntity8.

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedShapeshiftElement> bufferFromEntity9 = .GetBufferFromEntity<ProjectM.UnlockedShapeshiftElement>()
		  = bufferFromEntity9.

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedBlueprintElement> bufferFromEntity10 = .GetBufferFromEntity<ProjectM.UnlockedBlueprintElement>()
		  = bufferFromEntity10.

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedPassiveElement> bufferFromEntity11 = .GetBufferFromEntity<ProjectM.UnlockedPassiveElement>()
		  = bufferFromEntity11.

		Unity.Entities.BufferFromEntity`1<ProjectM.UnlockedAbilityElement> bufferFromEntity12 = .GetBufferFromEntity<ProjectM.UnlockedAbilityElement>()
		  = bufferFromEntity12.

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.RecipeData> componentDataFromEntity = .GetComponentDataFromEntity<ProjectM.RecipeData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.BlueprintData> componentDataFromEntity2 = .GetComponentDataFromEntity<ProjectM.BlueprintData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.VBloodAbilityData> componentDataFromEntity3 = .GetComponentDataFromEntity<ProjectM.VBloodAbilityData>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Attached> componentDataFromEntity4 = .GetComponentDataFromEntity<ProjectM.Attached>()

		Unity.Entities.ComponentDataFromEntity`1<ProjectM.Network.User> componentDataFromEntity5 = .GetComponentDataFromEntity<ProjectM.Network.User>()
		Unity.Entities.LookupCache m_Cache = componentDataFromEntity5.m_Cache
		system. = constant74
		system. = m_Cache
		system. = constant74
		system. = m_Cache
		system. = constant74
		system. = m_Cache
		system. = constant74
		system. = m_Cache

		if (prefabCollectionSystem == 0)
		    system. = constant74
		    system.m_StatePtr = m_Cache
		    system. = constant74
		    return system
		    throw new System.NullReferenceException()


