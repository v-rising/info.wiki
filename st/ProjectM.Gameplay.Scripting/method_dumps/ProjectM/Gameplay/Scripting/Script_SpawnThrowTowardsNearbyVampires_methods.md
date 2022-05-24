Type: Script_SpawnThrowTowardsNearbyVampires


	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.PrefabGuidComponent throwPrefab = this.ThrowPrefab
		ulong local5 = 0

		System.Int32 guidHash = throwPrefab.GuidHash
		System.Single radius = this.Radius
		System.Int32 count = this.Count
		System.Int32 maximumCount = this.MaximumCount
		ProjectM.Scripting.HitFilter hitFilter = this.HitFilter

		System.Boolean boolean = .AddComponentData<ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires_DataServer>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowTowardsNearbyVampires
	System.Void .ctor()
		this.Count = 1
		this.Radius = 10
		this.OffsetMin = 1.5
		this.OffsetMax = 2.5

		base..ctor()
		return


