Type: RepairstationDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.RepairstationDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.RepairstationData>()
		ProjectM.ManagedRepairStationData managedRepairStationData = new ProjectM.ManagedRepairStationData()

		managedRepairStationData..ctor()
		UnityEngine.Sprite infoSprite = this.InfoSprite
		managedRepairStationData.InfoSprite = infoSprite
		StunLocalization.LocalizationKey infoText = this.InfoText
		managedRepairStationData.InfoText = infoText

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedRepairStationData>()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.RepairstationData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.RepairstationDataComponent
	System.Void .ctor()

		base..ctor()
		return


