Type: Script_UnitSpawn


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> unitToSpawnPrefab = this.UnitToSpawnPrefab
		ulong local5 = 0

		ProjectM.PrefabGUID prefabGUID = unitToSpawnPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> unitSpawnBuffPrefab = this.UnitSpawnBuffPrefab

		ProjectM.PrefabGUID prefabGUID2 = unitSpawnBuffPrefab.GetPrefabGUID()
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> lifetimeBuffPrefab = this.LifetimeBuffPrefab
		System.Single proximityActivationRadius = this.ProximityActivationRadius
		System.Single proximityActivationTime = this.ProximityActivationTime

		ProjectM.PrefabGUID prefabGUID3 = lifetimeBuffPrefab.GetPrefabGUID()
		System.Single allyAllertRadius = this.AllyAllertRadius
		allyAllertRadius = local17

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_UnitSpawn_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_UnitSpawn
	System.Void .ctor()

		base..ctor()
		return


