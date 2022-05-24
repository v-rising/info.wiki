Type: RagdollForceSourceAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollForceSourceAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.RagdollSourceSettings sourceSetting = this.SourceSetting
		System.String _Guid = sourceSetting._Guid

		ProjectM.PrefabGUID prefabGUID = ProjectM.PrefabGUID.FromGuidString(_Guid) //(String assetGuid)
		System.Single forceModifier = this.ForceModifier

		System.Boolean boolean = .AddComponentData<ProjectM.RagdollForceSource>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RagdollForceSourceAuthoring
	System.Void .ctor()
		this.ForceModifier = 1

		base..ctor()
		return


