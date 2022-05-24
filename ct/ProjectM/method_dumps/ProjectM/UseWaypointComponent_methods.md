Type: UseWaypointComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.UseWaypointComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.UI.SCT_Type teleportBoundItemSctType = this.TeleportBoundItemSctType
		ulong local5 = 0
		StunLocalization.LocalizationKey teleportBoundItemText = this.TeleportBoundItemText
		StunLocalization.LocalizationKey toFewPortalUnlocked = this.ToFewPortalUnlocked
		StunLocalization.LocalizationKey hasCharmedUnitText = this.HasCharmedUnitText

		System.Int32 guidHash = teleportBoundItemSctType.GuidHash

		System.Boolean boolean = .AddComponentData<ProjectM.UseWaypoint>()

		System.Boolean boolean2 = .AddComponentData<ProjectM.UI.GoToHUDMenu>(entity, local5) //(Entity entity, T componentData)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.UseWaypointComponent
	System.Void .ctor()

		base..ctor()
		return


