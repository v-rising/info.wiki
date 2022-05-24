Type: UseCharacterHudProgressBarAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseCharacterHudProgressBarAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		UnityEngine.GameObject gameObject = base.gameObject

		ProjectM.LifetimeComponent component = gameObject.GetComponent<ProjectM.LifetimeComponent>()

		UnityEngine.GameObject gameObject2 = base.gameObject

		ProjectM.PrefabGuidComponent component2 = gameObject2.GetComponent<ProjectM.PrefabGuidComponent>()
		System.Int32 _GuidHash = component2._GuidHash
		ulong local11 = 0
		ulong local12 = 0
		System.Single duration = component.Duration

		[instruction error - managed method being called is null]
		ulong local14 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.Importance importance = this.Importance
		ProjectM.UI.HudShowFilter showFilter = this.ShowFilter
		ProjectM.UI.HudShowOn showOn = this.ShowOn

		System.Boolean boolean = .AddComponentData<ProjectM.UI.UseCharacterHudProgressBar>()
		ProjectM.UI.UseCharacterHudProgressBarManaged useCharacterHudProgressBarManaged = new ProjectM.UI.UseCharacterHudProgressBarManaged()

		useCharacterHudProgressBarManaged..ctor()
		StunLocalization.LocalizationKey name = this.Name
		useCharacterHudProgressBarManaged.Name = name
		UnityEngine.Color color = this.Color
		useCharacterHudProgressBarManaged.Color = color
		System.Boolean reverse = this.Reverse
		useCharacterHudProgressBarManaged.Reverse = reverse

		Unity.Entities.EntityManagerManagedComponentExtensions.AddComponentData<ProjectM.UI.UseCharacterHudProgressBarManaged>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseCharacterHudProgressBarAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.EntityCreator>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.UseCharacterHudProgressBarAuthoring
	System.Void .ctor()
		this.ShowFilter = 1
		this.Importance = 1

		UnityEngine.Color red = UnityEngine.Color.red
		this.Color = constant2

		base..ctor()
		return


