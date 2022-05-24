Type: GameDataConversionUtilities


	Generated Pseudocode:

	Declaring Type: GameDataConversionUtilities
	static UnityEngine.Component GetSafeAdditionalEntityCreationTarget(GameObjectConversionSystem conversionSystem)

		Unity.Entities.World world = conversionSystem.World

		ProjectM.PrefabCollectionConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionConversionSystem>()

		if (existingSystem != 0)
		    ProjectM.PrefabCollectionAuthoring prefabCollection = existingSystem.PrefabCollection
		    ulong local6 = 0

		    System.Boolean boolean = UnityEngine.Object.op_Equality(prefabCollection, local6) //(Object x, Object y)

		    if (boolean == False)
		        ProjectM.PrefabCollectionAuthoring prefabCollection2 = existingSystem.PrefabCollection
		        return prefabCollection2
		    endif
            
		    ulong local9 = 0
		    return local9
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameDataConversionUtilities
	static System.Void RegisterPrefab(GameObjectConversionSystem conversionSystem, ProjectM.PrefabGUID prefabGUID, ProjectM.AssetGuid assetGuid, Unity.Entities.Entity prefabEntity, System.String name, System.Boolean isSpawnable, System.String memberName, System.String fileName, System.Int32 lineNumber)
		System.Int32 local9 = prefabGUID.GuidHash

		Unity.Entities.World world = conversionSystem.World

		ProjectM.PrefabCollectionRegisterEventConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionRegisterEventConversionSystem>()

		existingSystem.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameDataConversionUtilities
	static System.Void RegisterDataEvent(GameObjectConversionSystem conversionSystem, ProjectM.PrefabGUID prefabGUID, T component)
		System.Int32 local3 = prefabGUID.GuidHash

		Unity.Entities.World world = conversionSystem.World

		ProjectM.PrefabCollectionRegisterEventConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionRegisterEventConversionSystem>()

		existingSystem.Update()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: GameDataConversionUtilities
	static System.Void RegisterManagedPrefabData(GameObjectConversionSystem conversionSystem, ProjectM.PrefabGUID prefabGUID, T component)
		System.Int32 local3 = prefabGUID.GuidHash

		Unity.Entities.World world = conversionSystem.World

		ProjectM.PrefabCollectionRegisterEventConversionSystem existingSystem = world.GetExistingSystem<ProjectM.PrefabCollectionRegisterEventConversionSystem>()

		existingSystem.Update()
		return
		throw new System.NullReferenceException()


