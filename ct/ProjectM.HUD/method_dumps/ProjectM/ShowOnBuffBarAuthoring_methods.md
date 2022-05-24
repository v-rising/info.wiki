Type: ShowOnBuffBarAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ShowOnBuffBarAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.ShowOnBuffBarData showOnBuffBarData = new ProjectM.ShowOnBuffBarData()

		showOnBuffBarData..ctor()
		System.Boolean useParentNameAndDescription = this.UseParentNameAndDescription
		showOnBuffBarData.UseParentNameAndDescription = useParentNameAndDescription
		StunLocalization.LocalizationKey header = this.Header
		showOnBuffBarData.Header = header
		ProjectM.UI.LocalizedStringBuilder descriptionBuilder = this.DescriptionBuilder

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.UI.LocalizedStringBuilderBase localizedStringBuilderBase = .Convert()
		showOnBuffBarData.Description = constant14
		UnityEngine.Sprite icon = this.Icon
		showOnBuffBarData.Icon = icon

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.ShowOnBuffBarData>()
		System.Boolean isDebuff = this.IsDebuff
		System.Boolean displayLifetime = this.DisplayLifetime

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.ShowOnBuffBar>()

		if (this.UseParentNameAndDescription != False)

		    System.Boolean boolean2 = .AddComponent<ProjectM.AbilityOwner>(entity) //(Entity entity)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowOnBuffBarAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.Buff>(this) //(StunlockBehaviour componentSource)

		if (this.UseParentNameAndDescription != False)

		    syncedCollection.Include<ProjectM.AbilityOwner>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ShowOnBuffBarAuthoring
	System.Void .ctor()
		this.DisplayLifetime = True

		base..ctor()
		return


