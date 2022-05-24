Type: StationBonusDataComponent


	Generated Pseudocode:

	Declaring Type: ProjectM.StationBonusDataComponent
	System.Void Convert(Unity.Entities.Entity entity, Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)

		ProjectM.PrefabGuidComponent component = base.GetComponent<ProjectM.PrefabGuidComponent>()

		System.Int32 guidHash = component.GuidHash
		System.Single modificationValue = this.ModificationValue
		ProjectM.StationBonusType bonusType = this.BonusType
		ProjectM.StationBonusRequirement requirement = this.Requirement

		System.Boolean boolean = .AddComponentData<ProjectM.StationBonusData>()
		ProjectM.ManagedStationBonusData managedStationBonusData = new ProjectM.ManagedStationBonusData()

		managedStationBonusData..ctor()
		ProjectM.StationBonusType bonusType2 = this.BonusType
		managedStationBonusData.BonusType = bonusType2
		ProjectM.StationBonusRequirement requirement2 = this.Requirement
		managedStationBonusData.Requirement = requirement2
		System.Single modificationValue2 = this.ModificationValue
		managedStationBonusData.ModificationValue = modificationValue2
		UnityEngine.Sprite icon_Unlocked = this.Icon_Unlocked
		managedStationBonusData.Icon_Unlocked = icon_Unlocked
		UnityEngine.Sprite icon_Locked = this.Icon_Locked
		managedStationBonusData.Icon_Locked = icon_Locked
		UnityEngine.Sprite icon_Bonus = this.Icon_Bonus
		managedStationBonusData.Icon_Bonus = icon_Bonus
		StunLocalization.LocalizationKey bonusKey = this.BonusKey
		managedStationBonusData.BonusKey = bonusKey
		UnityEngine.Sprite icon_Unlocked_TextImage = this.Icon_Unlocked_TextImage
		managedStationBonusData.Icon_Unlocked_TextImage = icon_Unlocked_TextImage
		UnityEngine.Sprite icon_Locked_TextImage = this.Icon_Locked_TextImage
		managedStationBonusData.Icon_Locked_TextImage = icon_Locked_TextImage
		StunLocalization.LocalizationKey textRequirements = this.TextRequirements
		managedStationBonusData.TextRequirements = textRequirements
		StunLocalization.LocalizationKey textBonus = this.TextBonus
		managedStationBonusData.TextBonus = textBonus

		GameDataConversionUtilities.RegisterManagedPrefabData<ProjectM.ManagedStationBonusData>()

		GameDataConversionUtilities.RegisterDataEvent<ProjectM.StationBonusData>()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.StationBonusDataComponent
	System.Void .ctor()

		base..ctor()
		return


