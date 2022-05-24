Type: ServantPortraitComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.Portrait.ServantPortraitComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()
		ProjectM.Portrait.ServantPortraitData servantPortraitData = new ProjectM.Portrait.ServantPortraitData()

		servantPortraitData..ctor()
		UnityEngine.Sprite normalPortrait = this.NormalPortrait
		servantPortraitData.NormalPortrait = normalPortrait
		UnityEngine.Sprite vampirePortrait = this.VampirePortrait
		servantPortraitData.VampirePortrait = vampirePortrait

		System.Int32 guidHash = component.GuidHash

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.Portrait.ServantPortraitData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.Portrait.ServantPortraitComponent
	System.Void .ctor()

		base..ctor()
		return


