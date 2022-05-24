Type: MapIconAuthoring


	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconAuthoring
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash

		System.Boolean boolean = .AddComponent<ProjectM.MapIconPosition>(entity) //(Entity entity)

		System.Boolean boolean2 = .AddComponent<ProjectM.MapIconTargetEntity>(entity) //(Entity entity)
		System.Boolean isSiegeWeapon = this.IsSiegeWeapon
		System.Single revealDistance = this.RevealDistance
		StunLocalization.LocalizationKey headerLocalizedKey = this.HeaderLocalizedKey
		StunLocalization.LocalizationKey subHeaderLocalizedKey = this.SubHeaderLocalizedKey
		System.Boolean showOnMinimap = this.ShowOnMinimap
		System.Boolean showOutsideVision = this.ShowOutsideVision
		System.Boolean clampOnMinimap = this.ClampOnMinimap
		System.Boolean requiresReveal = this.RequiresReveal
		System.Boolean skipRevealForDestroy = this.SkipRevealForDestroy
		System.Boolean skipRevealForMove = this.SkipRevealForMove
		ulong local21 = 0
		System.Int32 renderOrder = this.RenderOrder

		System.Boolean boolean3 = .AddComponentData<ProjectM.MapIconData>()
		ProjectM.ManagedMapIconData managedMapIconData = new ProjectM.ManagedMapIconData()

		managedMapIconData..ctor()
		managedMapIconData.PrefabGUID = guidHash
		ProjectM.MapIconState hoverState = this.HoverState
		managedMapIconData.HoverState = hoverState
		  = this.
		managedMapIconData.HoverState = subHeaderLocalizedKey
		  = this.
		managedMapIconData.HoverState = hoverState
		System.Single single = this.HoverState.Header.Color.g
		managedMapIconData.HoverState = single
		ProjectM.MapIconLabelSettings subHeader = this.HoverState.SubHeader
		managedMapIconData.HoverState = subHeader
		ProjectM.MapIconState normalState = this.NormalState
		managedMapIconData.NormalState = normalState
		  = this.
		managedMapIconData.NormalState = single
		  = this.
		managedMapIconData.NormalState = normalState
		System.Single single2 = this.NormalState.Header.Color.g
		managedMapIconData.NormalState = single2
		ProjectM.MapIconLabelSettings subHeader2 = this.NormalState.SubHeader
		managedMapIconData.NormalState = subHeader2
		ProjectM.MapIconStates[] visualOverrides = this.VisualOverrides
		managedMapIconData.VisualOverrides = visualOverrides
		StunLocalization.LocalizationKey headerLocalizedKey2 = this.HeaderLocalizedKey
		managedMapIconData.HeaderLocalizedKey = headerLocalizedKey2
		StunLocalization.LocalizationKey subHeaderLocalizedKey2 = this.SubHeaderLocalizedKey
		managedMapIconData.SubHeaderLocalizedKey = subHeaderLocalizedKey2
		System.Boolean showObjectRotation = this.ShowObjectRotation
		managedMapIconData.ShowObjectRotation = showObjectRotation

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedMapIconData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconAuthoring
	System.Void GetRequiredNetworked(ProjectM.SyncedCollection syncedCollection)

		syncedCollection.Include<ProjectM.MapIconPosition>(this) //(StunlockBehaviour componentSource)

		syncedCollection.Include<ProjectM.MapIconTargetEntity>(this) //(StunlockBehaviour componentSource)

		syncedCollection.WillBeSimulated<Unity.Transforms.Translation>(this) //(StunlockBehaviour componentSource)

		if (this.ShowObjectRotation != False)

		    syncedCollection.Include<Unity.Transforms.Rotation>(this) //(StunlockBehaviour componentSource)
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconAuthoring
	System.Void OnValidate()
		ProjectM.MapIconStates[] visualOverrides = this.VisualOverrides

		if (visualOverrides != 0)
		    ulong local2 = 0

		    while (local2 < visualOverrides.Length)
		        System.Int32 0 = 0

		        System.String string = local2.ToString()
		        local4 = local2
		        local4.m_value = string
		        ProjectM.MapIconStates[] visualOverrides2 = this.VisualOverrides
		        local2 += 1
		    endwhile
            
		endif
        
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.MapIconAuthoring
	System.Void .ctor()
		this.ShowOnMinimap = True
		this.ShowOutsideVision = True
		this.FadeDuration = 0.1

		base..ctor()
		return


