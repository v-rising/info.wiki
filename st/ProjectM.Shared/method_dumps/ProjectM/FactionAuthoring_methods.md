Type: FactionAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.FactionAsset factionAsset = this.FactionAsset
		System.String _Guid = factionAsset._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Int32 local8 = prefabGUID.GuidHash

		ProjectM.ModifiablePrefabGUID modifiablePrefabGUID = ProjectM.ModifiablePrefabGUID.Create()
		System.UInt16 _Identifier = modifiablePrefabGUID._Identifier

		System.Boolean boolean = .AddComponentData<ProjectM.FactionReference>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.FactionReference>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.FactionAuthoring
	System.Void .ctor()

		base..ctor()
		return


