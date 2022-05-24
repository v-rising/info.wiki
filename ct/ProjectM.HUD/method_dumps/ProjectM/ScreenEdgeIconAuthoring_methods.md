Type: ScreenEdgeIconAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.ScreenEdgeIconAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ScreenEdgeIconData iconData = this.IconData
		ulong local6 = 0

		System.Boolean boolean = UnityEngine.Object.op_Inequality(iconData, local6) //(Object x, Object y)

		if (boolean == False)

		    UnityEngine.GameObject gameObject = base.gameObject

		    System.String name = gameObject.name

		    System.String string = System.String.Concat("IconData not set in ", name, "! Skipping convertion! (Try a Reimport or select an Object.)") //(String str0, String str1, String str2)

		    UnityEngine.Debug.LogWarning(string) //(Object message)
		    return
		endif
        

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		System.Boolean onlyShowIfOwner = this.OnlyShowIfOwner
		System.Boolean onlyShowIfAlly = this.OnlyShowIfAlly

		System.Boolean boolean2 = .AddComponentData<ProjectM.ScreenEdgeIcon>()
		ProjectM.ScreenEdgeIconDataComponent screenEdgeIconDataComponent = new ProjectM.ScreenEdgeIconDataComponent()

		screenEdgeIconDataComponent..ctor()
		ScreenEdgeIconData iconData2 = this.IconData
		UnityEngine.Sprite icon = iconData2.Icon
		screenEdgeIconDataComponent.Icon = icon
		ScreenEdgeIconData iconData3 = this.IconData
		System.Boolean showArrow = iconData3.ShowArrow
		screenEdgeIconDataComponent.ShowArrow = showArrow
		ScreenEdgeIconData iconData4 = this.IconData
		System.Boolean showDistance = iconData4.ShowDistance
		screenEdgeIconDataComponent.ShowDistance = showDistance
		ScreenEdgeIconData iconData5 = this.IconData
		System.Boolean hideDistanceWhenClose = iconData5.HideDistanceWhenClose
		screenEdgeIconDataComponent.HideDistanceWhenClose = hideDistanceWhenClose

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ScreenEdgeIconDataComponent>()

		System.Boolean boolean3 = .HasComponent<ProjectM.EntityOwner>(entity) //(Entity entity)

		if (boolean3 == False)

		    System.Boolean boolean4 = .AddComponent<ProjectM.EntityOwner>(entity) //(Entity entity)
		    throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ScreenEdgeIconAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.EntityOwner>(this) //(StunlockBehaviour componentSource)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ScreenEdgeIconAuthoring
	System.Void .ctor()

		base..ctor()
		return


