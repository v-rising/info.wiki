Type: GlobalPatrolInstanceData


	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset/GlobalPatrolInstanceData
	System.Object Clone()

		System.Object object = base.MemberwiseClone()
		return object



	Generated Pseudocode:

	Declaring Type: ProjectM.Terrain.WorldAsset/GlobalPatrolInstanceData
	System.Void .ctor()
		this.InstanceCount = 1
		ProjectM.WeakAssetReference`1<ProjectM.UnitCompositionAuthoring> weakAssetReference = new ProjectM.WeakAssetReference`1<ProjectM.UnitCompositionAuthoring>()

		weakAssetReference..ctor()
		this.UnitCompositionPrefab = weakAssetReference
		ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent> weakAssetReference2 = new ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>()

		weakAssetReference2..ctor()
		this.SingleSpawnPrefab = weakAssetReference2

		base..ctor()
		return


