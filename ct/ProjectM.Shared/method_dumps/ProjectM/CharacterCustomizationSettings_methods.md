Type: CharacterCustomizationSettings


	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCustomizationSettings
	System.Int32 get_GuidHash()
		System.String _Guid = this._Guid

		System.Object object = _Guid.Clone()
		return object
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCustomizationSettings
	System.Void Convert(Unity.Entities.EntityManager dstManager, GameObjectConversionSystem conversionSystem)
		ProjectM.ColorCollection skintoneColors = this.SkintoneColors
		UnityEngine.Color[] colors = skintoneColors.Colors
		System.Int32 length = colors.Length
		ProjectM.ColorCollection eyeColors = this.EyeColors
		UnityEngine.Color[] colors2 = eyeColors.Colors
		System.Int32 length2 = colors2.Length
		ProjectM.ColorCollection hairColors = this.HairColors
		UnityEngine.Color[] colors3 = hairColors.Colors
		System.Int32 length3 = colors3.Length
		ProjectM.FeaturesCollection maleFaces = this.MaleFaces
		ProjectM.Feature[] entries = maleFaces.Entries
		System.Int32 length4 = entries.Length
		ProjectM.FeaturesCollection maleHairs = this.MaleHairs
		ProjectM.Feature[] entries2 = maleHairs.Entries
		System.Int32 length5 = entries2.Length
		ProjectM.FeaturesCollection maleFeatures = this.MaleFeatures
		ProjectM.Feature[] entries3 = maleFeatures.Entries
		System.Int32 length6 = entries3.Length
		ProjectM.FeaturesCollection maleAccessories = this.MaleAccessories
		ProjectM.Feature[] entries4 = maleAccessories.Entries
		System.Int32 length7 = entries4.Length
		ProjectM.FeaturesCollection femaleFaces = this.FemaleFaces
		ProjectM.Feature[] entries5 = femaleFaces.Entries
		System.Int32 length8 = entries5.Length
		ProjectM.FeaturesCollection femaleHairs = this.FemaleHairs
		ProjectM.Feature[] entries6 = femaleHairs.Entries
		System.Int32 length9 = entries6.Length
		ProjectM.FeaturesCollection femaleFeatures = this.FemaleFeatures
		ProjectM.Feature[] entries7 = femaleFeatures.Entries
		System.Int32 length10 = entries7.Length
		ProjectM.FeaturesCollection femaleAccessories = this.FemaleAccessories
		ProjectM.Feature[] entries8 = femaleAccessories.Entries
		System.Int32 length11 = entries8.Length

		Unity.Entities.Entity entity = conversionSystem.CreateAdditionalEntity(this) //(Object uobject)
		System.String _Guid = this._Guid

		System.Int32 hashCode = _Guid.GetHashCode()

		System.Boolean boolean = _Guid.AddComponentData<ProjectM.PrefabGUID>()
		ulong local42 = 0

		System.Boolean boolean2 = _Guid.AddComponentData<Unity.Entities.Prefab>(entity, local42) //(Entity entity, T componentData)

		System.Boolean boolean3 = _Guid.AddComponentData<ProjectM.CharacterCustomizationSettingsComponent>(entity, local42) //(Entity entity, T componentData)

		Unity.Entities.DynamicBuffer`1<ProjectM.MaleFacesEntry> dynamicBuffer = _Guid.AddBuffer<ProjectM.MaleFacesEntry>(entity) //(Entity entity)
		ProjectM.FeaturesCollection maleFaces2 = this.MaleFaces
		ProjectM.Feature[] entries9 = maleFaces2.Entries
		ulong local48 = 0
		ulong local49 = 0
		System.Int32 length12 = entries9.Length

		if (local49 < length12)
		    ProjectM.Feature feature = entries9[local48]
		    ProjectM.Shared.UserContentFlags requirements = feature.Requirements

		    System.Int32 int32 = feature.Add(requirements) //(T elem)
		    local48 += 1
		endif
        

		Unity.Entities.DynamicBuffer`1<ProjectM.MaleHairsEntry> dynamicBuffer2 = local49.AddBuffer<ProjectM.MaleHairsEntry>(entity) //(Entity entity)
		ProjectM.FeaturesCollection maleHairs2 = this.MaleHairs
		ProjectM.Feature[] entries10 = maleHairs2.Entries
		ulong local57 = 0
		ulong local58 = 0
		System.Int32 length13 = entries10.Length

		if (local58 >= length13)
            goto INSN_1827BCF50
        endif
		ProjectM.Feature feature2 = entries10[local57]
		ProjectM.Shared.UserContentFlags requirements2 = feature2.Requirements

		System.Int32 int322 = feature2.Add(requirements2) //(T elem)
		local57 += 1

		INSN_1827BCF50:

		Unity.Entities.DynamicBuffer`1<ProjectM.MaleFeaturesEntry> dynamicBuffer3 = local57.AddBuffer<ProjectM.MaleFeaturesEntry>()
		ProjectM.FeaturesCollection maleFeatures2 = this.MaleFeatures
		ProjectM.Feature[] entries11 = maleFeatures2.Entries
		ulong local66 = 0
		ulong local67 = 0
		System.Int32 length14 = entries11.Length

		if (local67 >= length14)
            goto INSN_1827BCFCA
        endif
		ProjectM.Feature feature3 = entries11[local66]
		ProjectM.Shared.UserContentFlags requirements3 = feature3.Requirements

		System.Int32 int323 = feature3.Add(requirements3) //(T elem)
		local66 += 1

		INSN_1827BCFCA:

		Unity.Entities.DynamicBuffer`1<ProjectM.MaleAccessoriesEntry> dynamicBuffer4 = local66.AddBuffer<ProjectM.MaleAccessoriesEntry>()
		ProjectM.FeaturesCollection maleAccessories2 = this.MaleAccessories
		ProjectM.Feature[] entries12 = maleAccessories2.Entries
		ulong local75 = 0
		ulong local76 = 0
		System.Int32 length15 = entries12.Length

		if (local76 >= length15)
            goto INSN_1827BD040
        endif
		ProjectM.Feature feature4 = entries12[local75]
		ProjectM.Shared.UserContentFlags requirements4 = feature4.Requirements

		System.Int32 int324 = feature4.Add(requirements4) //(T elem)
		local75 += 1

		INSN_1827BD040:

		Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFacesEntry> dynamicBuffer5 = local75.AddBuffer<ProjectM.FemaleFacesEntry>()
		ProjectM.FeaturesCollection femaleFaces2 = this.FemaleFaces
		ProjectM.Feature[] entries13 = femaleFaces2.Entries
		ulong local84 = 0
		ulong local85 = 0
		System.Int32 length16 = entries13.Length

		if (local85 >= length16)
            goto INSN_1827BD0BA
        endif
		ProjectM.Feature feature5 = entries13[local84]
		ProjectM.Shared.UserContentFlags requirements5 = feature5.Requirements

		System.Int32 int325 = feature5.Add(requirements5) //(T elem)
		local84 += 1

		INSN_1827BD0BA:

		Unity.Entities.DynamicBuffer`1<ProjectM.FemaleHairsEntry> dynamicBuffer6 = local84.AddBuffer<ProjectM.FemaleHairsEntry>()
		ProjectM.FeaturesCollection femaleHairs2 = this.FemaleHairs
		ProjectM.Feature[] entries14 = femaleHairs2.Entries
		ulong local93 = 0
		ulong local94 = 0
		System.Int32 length17 = entries14.Length

		if (local94 >= length17)
            goto INSN_1827BD130
        endif
		ProjectM.Feature feature6 = entries14[local93]
		ProjectM.Shared.UserContentFlags requirements6 = feature6.Requirements

		System.Int32 int326 = feature6.Add(requirements6) //(T elem)
		local93 += 1

		INSN_1827BD130:

		Unity.Entities.DynamicBuffer`1<ProjectM.FemaleFeaturesEntry> dynamicBuffer7 = local93.AddBuffer<ProjectM.FemaleFeaturesEntry>()
		ProjectM.FeaturesCollection femaleFeatures2 = this.FemaleFeatures
		ProjectM.Feature[] entries15 = femaleFeatures2.Entries
		ulong local102 = 0
		ulong local103 = 0
		System.Int32 length18 = entries15.Length

		if (local103 >= length18)
            goto INSN_1827BD1AA
        endif
		ProjectM.Feature feature7 = entries15[local102]
		ProjectM.Shared.UserContentFlags requirements7 = feature7.Requirements

		System.Int32 int327 = feature7.Add(requirements7) //(T elem)
		local102 += 1

		INSN_1827BD1AA:

		Unity.Entities.DynamicBuffer`1<ProjectM.FemaleAccessoriesEntry> dynamicBuffer8 = local102.AddBuffer<ProjectM.FemaleAccessoriesEntry>()
		ProjectM.FeaturesCollection femaleAccessories2 = this.FemaleAccessories
		ProjectM.Feature[] entries16 = femaleAccessories2.Entries
		ulong local111 = 0
		ulong local112 = 0
		System.Int32 length19 = entries16.Length

		if (local112 >= length19)
            goto INSN_1827BD220
        endif
		ProjectM.Feature feature8 = entries16[local111]
		ProjectM.Shared.UserContentFlags requirements8 = feature8.Requirements

		System.Int32 int328 = feature8.Add(requirements8) //(T elem)
		local111 += 1

		INSN_1827BD220:

		System.String name = base.name

		System.String string = System.String.Concat("(CharacterCustomizationSettingsComponent) ", name) //(String str0, String str1)

		ProjectM.AssetGuid assetGuid = ProjectM.AssetGuid.FromString("(CharacterCustomizationSettingsComponent) ") //(String hexString)

		GameDataConversionUtilities.RegisterPrefab()
		return
		throw new System.NullReferenceException()



	Generated Pseudocode:

	Declaring Type: ProjectM.CharacterCustomizationSettings
	System.Void .ctor()

		base..ctor()
		return


