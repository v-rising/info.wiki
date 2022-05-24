Type: DescriptionComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.DescriptionComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder = this.DescriptionBuilder

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = .Convert()

		System.Boolean boolean = .AddComponentData<ProjectM.Description>()
		ProjectM.ManagedDescriptionData managedDescriptionData = new ProjectM.ManagedDescriptionData()

		managedDescriptionData..ctor()
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder2 = this.DescriptionBuilder

		UnityEngine.GameObject gameObject2 = base.gameObject

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase2 = .Convert()
		managedDescriptionData.Description = constant21

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedDescriptionData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.DescriptionComponent
	System.Void .ctor()

		base..ctor()
		return


