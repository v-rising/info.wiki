Type: ServantPerkCollectionAsset


	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPerkCollectionAsset
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ulong local3 = 0
		ulong local4 = 0

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantBloodTypePerkElement> dynamicBuffer = .AddBuffer<ProjectM.ServantBloodTypePerkElement>()
		ProjectM.ServantPerkCollectionAsset/BloodTypePerk_Editor[] bloodTypePerks = this.BloodTypePerks
		System.Int32 length = bloodTypePerks.Length

		if (local4 < length)
		    ProjectM.ServantPerkCollectionAsset/BloodTypePerk_Editor bloodTypePerk_Editor = bloodTypePerks[local4]
		    ProjectM.UI.UnitBloodType bloodType = bloodTypePerk_Editor.BloodType

		    System.Int32 guidHash = bloodType.GuidHash
		    ProjectM.WeakAssetReference`1<ProjectM.PerkDataAsset> perkAsset = bloodTypePerk_Editor.PerkAsset

		    ProjectM.PrefabGUID prefabGUID = perkAsset.GetPrefabGUID()

		    System.Int32 int32 = .Add(guidHash) //(T elem)
		    local4 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.ServantFactionPerkElement> dynamicBuffer2 = .AddBuffer<ProjectM.ServantFactionPerkElement>()
		ProjectM.ServantPerkCollectionAsset/FactionPerk_Editor[] factionPerks = this.FactionPerks
		System.Int32 length2 = factionPerks.Length

		if (local4 >= length2)
            goto INSN_184804E5C
        endif
		ProjectM.ServantPerkCollectionAsset/FactionPerk_Editor factionPerk_Editor = factionPerks[local4]
		ProjectM.FactionAsset faction = factionPerk_Editor.Faction
		ProjectM.WeakAssetReference`1<ProjectM.PerkDataAsset> perkAsset2 = factionPerk_Editor.PerkAsset
		ProjectM.FactionEnum membership = faction.Membership

		ProjectM.PrefabGUID prefabGUID2 = perkAsset2.GetPrefabGUID()

		System.Int32 int322 = .Add(membership) //(T elem)
		local4 += 1

		INSN_184804E5C:

		System.Boolean boolean = .AddComponent<ProjectM.ServantPerkCollectionSingleton>(entity) //(Entity entity)
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.ServantPerkCollectionAsset
	System.Void .ctor()

		base..ctor()
		return


