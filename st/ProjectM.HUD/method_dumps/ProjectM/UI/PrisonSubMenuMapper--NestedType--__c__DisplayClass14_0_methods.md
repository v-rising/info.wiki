Type: <>c__DisplayClass14_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper/<>c__DisplayClass14_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.PrisonSubMenuMapper/<>c__DisplayClass14_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.PrisonSubMenu menu)
		. = 18446744073709551614
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local7 = 0
		ulong local10 = 0
		System.Int32 88 = 88
		ulong local12 = 0
		ulong local13 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = local13.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.PrisonSubMenuMapper/PrisonTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.PrisonSubMenuMapper/PrisonTarget componentData = .GetComponentData<ProjectM.UI.PrisonSubMenuMapper/PrisonTarget>(menuEntity) //(Entity entity)
		endif
        
		  = boolean.

		.Clear()

		.Clear()

		.Clear()
		 += 48

		.Clear()

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		Unity.Entities.Entity progressionEntity = this.progressionEntity

		System.Boolean boolean2 = .HasComponent<ProjectM.UnlockedRecipeElement>(progressionEntity) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181024A20
        endif

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedRecipeElement> buffer = .GetBuffer<ProjectM.UnlockedRecipeElement>()

		System.Int32 length = .Length

		if (length <= 0)
            goto INSN_181024A20
        endif

		ProjectM.UnlockedRecipeElement item = .Item

		if (item == 0)
            goto INSN_181024A06
        endif
		ProjectM.PrefabGUID local32 = item.UnlockedRecipe

		System.Boolean boolean3 = item.Add(local32) //(T item)

		INSN_181024A06:
		local4 += 1

		System.Int32 length2 = .Length

		INSN_181024A20:

		Unity.Entities.EntityManager entityManager5 = .EntityManager
		Unity.Entities.Entity progressionEntity2 = this.progressionEntity

		System.Boolean boolean4 = .HasComponent<ProjectM.UnlockedBlueprintElement>(progressionEntity2) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181024B23
        endif

		Unity.Entities.EntityManager entityManager6 = .EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.UnlockedBlueprintElement> buffer2 = .GetBuffer<ProjectM.UnlockedBlueprintElement>()

		System.Int32 length3 = .Length

		if (length3 <= 0)
            goto INSN_181024B23
        endif

		ProjectM.UnlockedBlueprintElement item2 = .Item

		if (item2 == 0)
            goto INSN_181024B07
        endif
		local4 += 48

		ProjectM.UnlockedBlueprintElement item3 = .Item
		ProjectM.PrefabGUID local47 = item3.UnlockedBlueprint

		System.Boolean boolean5 = local4.Add(local47) //(T item)

		INSN_181024B07:
		local4 += 1

		System.Int32 length4 = .Length

		INSN_181024B23:

		Unity.Entities.EntityManager entityManager7 = .EntityManager

		System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.PrisonCell>(entityManager7, local12, local3) //(EntityManager entityManager, Entity entity, T& component)

		if (boolean6 == False)
            goto INSN_181024CA2
        endif

		System.Boolean boolean7 = .TryGetSyncedEntity(local4) //(Entity& entity)

		if (boolean7 != False)
            goto INSN_181024B81
        endif
		ulong local55 = 0

		INSN_181024B81:
		ulong local56 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]
		UnityEngine.GameObject parent_FullCell = menu.Parent_FullCell

		StunShared.UI.UIHelper.SetActive(parent_FullCell, boolean7) //(GameObject gameObject, Boolean isActive)
		UnityEngine.GameObject parent_EmptyCell = menu.Parent_EmptyCell

		StunShared.UI.UIHelper.SetActive(parent_EmptyCell, boolean7) //(GameObject gameObject, Boolean isActive)

		if (boolean7 != False)
            goto INSN_181024F75
        endif

		Unity.Entities.EntityManager entityManager8 = parent_EmptyCell.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.FollowerBuffer> buffer3 = .GetBuffer<ProjectM.FollowerBuffer>()
		ProjectM.UI.SimpleStunButton button_Imprison = menu.Button_Imprison

		System.Int32 length5 = .Length
		System.Boolean local69 = length5 > 0

		button_Imprison.interactable = local69
		LocalizedText label_ImprisonInfo = menu.Label_ImprisonInfo
		ProjectM.UI.SimpleStunButton button_Imprison2 = menu.Button_Imprison

		if ( == local4)
            goto INSN_181024C78
        endif

		INSN_181024C78:
		StunLocalization.LocalizationKey lKey_Imprison_NoUnit = menu.LKey_Imprison_NoUnit

		label_ImprisonInfo.Set(lKey_Imprison_NoUnit) //(LocalizationKey localizationKey)

		INSN_181024CA2:

		Unity.Entities.EntityManager entityManager9 = label_ImprisonInfo.EntityManager

		System.Boolean boolean8 = .Exists(local12) //(Entity entity)

		if (boolean8 == False)
            goto INSN_1810265CE
        endif

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean9 = .HasComponent<ProjectM.QueuedWorkstationCraftAction>(local12) //(Entity entity)

		if (boolean9 == False)
            goto INSN_1810265CE
        endif

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		ProjectM.CastleWorkstation componentData2 = .GetComponentData<ProjectM.CastleWorkstation>()
		ProjectM.WorkstationLevel workstationLevel = componentData2.WorkstationLevel
		ulong local87 = 0

		Unity.Entities.EntityManager entityManager12 = .EntityManager

		System.Boolean boolean10 = .HasComponent<ProjectM.CastleBuilding.CastleHeartConnection>(local12) //(Entity entity)

		if (boolean10 == False)
            goto INSN_181024E45
        endif

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		ProjectM.CastleBuilding.CastleHeartConnection componentData3 = .GetComponentData<ProjectM.CastleBuilding.CastleHeartConnection>()
		  = componentData3.

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		System.Boolean boolean11 = EntityManagerExtensions.TryGetComponentData<ProjectM.Pylonstation>()

		if (boolean11 == False)
            goto INSN_181024E45
        endif

		System.Boolean isProcessing = .IsProcessing
		System.Int64 local99 = 1

		INSN_181024E45:

		Unity.Entities.EntityManager entityManager15 = local99.EntityManager

		Unity.Entities.DynamicBuffer`1<ProjectM.StationBonusBuffer> buffer4 = .GetBuffer<ProjectM.StationBonusBuffer>()

		System.Int32 length6 = .Length

		if (length6 <= 0)
            goto INSN_1810255C0
        endif

		ProjectM.StationBonusBuffer item4 = .Item
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID,ProjectM.StationBonusData> StationBonusLookupMap = gameDataSystem.<StationBonusLookupMap>k__BackingField
		ProjectM.PrefabGUID local108 = item4.StationBonusGuid

		System.Boolean boolean12 = .TryGetValue(local108, local7) //(TKey key, TValue& item)

		if (boolean12 == False)
            goto INSN_1810255A0
        endif
		ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		ProjectM.ManagedDataRegistry managedDataRegistry = gameDataSystem2.ManagedDataRegistry

		System.Boolean boolean13 = .TryGet<ProjectM.ManagedStationBonusData>(local7, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean13 == False)
            goto INSN_1810255A0
        endif

		if (local7 == 0)
            goto INSN_18102536B
        endif

		if (local7 == 0)
            goto INSN_18102535E
        endif

		if (local7 == 0)
            goto INSN_181025351
        endif

		if (local7 != 1)
            goto INSN_181025376
        endif

		INSN_181024F75:

		Unity.Entities.EntityManager entityManager16 = local7.EntityManager

		ProjectM.CharacterHUD componentData4 = .GetComponentData<ProjectM.CharacterHUD>()
		  = componentData4.
		System.Byte byte0010 = componentData4.Name.bytes.offset0016.byte0010
		System.Byte byte00102 = componentData4.Name.bytes.offset0032.byte0010
		System.Byte byte0058 = componentData4.Name.bytes.byte0058
		System.Int32 int32 = componentData4.LocalizedName._b
		System.Int32 int322 = componentData4.LocalizedDesc._b
		System.Int32 enemyColorTeamIndex = componentData4.EnemyColorTeamIndex

		Unity.Entities.EntityManager entityManager17 = .EntityManager

		ProjectM.BloodConsumeSource componentData5 = .GetComponentData<ProjectM.BloodConsumeSource>()
		System.Boolean canBeConsumed = componentData5.CanBeConsumed

		Unity.Entities.EntityManager entityManager18 = .EntityManager

		ProjectM.Torture componentData6 = .GetComponentData<ProjectM.Torture>(local4) //(Entity entity)
		LocalizedText label_PrisonerTorture = menu.Label_PrisonerTorture

		System.String string = .ToString("N0") //(String format)

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		System.String format = localizedKeyValue.IntValue.Format
		System.String format2 = localizedKeyValue.FloatValue.Format
		System.Type _ValueType = localizedKeyValue._ValueType

		label_PrisonerTorture.SetKeyValue()
		LocalizedText label_PrisonerName = menu.Label_PrisonerName

		label_PrisonerName.Set()
		LocalizedText label_PrisonerBlood = menu.Label_PrisonerBlood

		StunLocalization.LocalizedKeyValue localizedKeyValue2 = StunLocalization.LocalizedKeyValue.Create()
		System.String format3 = localizedKeyValue2.IntValue.Format
		System.String format4 = localizedKeyValue2.FloatValue.Format
		System.Type _ValueType2 = localizedKeyValue2._ValueType

		label_PrisonerBlood.SetKeyValue()

		label_PrisonerBlood.UpdateHealth(menu, local4) //(PrisonSubMenu menu, Entity prisoner)
		  = localizedKeyValue2.

		ProjectM.ManagedDataRegistry managedDataRegistry2 = label_PrisonerBlood.ManagedDataRegistry

		System.Boolean boolean14 = .TryGet<ProjectM.UI.ManagedUnitBloodTypeData>()

		if (boolean14 == False)
            goto INSN_181024CAA
        endif
		LocalizedText label_PrisonerBlood2 = menu.Label_PrisonerBlood
		  = local4.

		System.String string2 = StunLocalization.Localization.Get()

		StunLocalization.LocalizedKeyValue localizedKeyValue3 = StunLocalization.LocalizedKeyValue.Create()
		System.String format5 = localizedKeyValue3.IntValue.Format
		System.String format6 = localizedKeyValue3.FloatValue.Format
		System.Type _ValueType3 = localizedKeyValue3._ValueType

		label_PrisonerBlood2.SetKeyValue()
		UnityEngine.UI.Image image_Prisoner_BloodType = menu.Image_Prisoner_BloodType
		  = local4.

		image_Prisoner_BloodType.set_sprite()

		INSN_181025351:

		INSN_18102535E:

		INSN_18102536B:

		INSN_181025376:
		ProjectM.UI.CastleFloorsLocalizationKeys castleFloorsLocalizationKeys = menu.CastleFloorsLocalizationKeys

		ProjectM.UI.GameplayHelper.TryGetCastleFloorName(local7, castleFloorsLocalizationKeys, local3, local7) //(StationBonusRequirement requirement, CastleFloorsLocalizationKeys castleFloorsLocalizationKeys, CastleFloorTypes matchingFloorType, Nullable`1& floorType)
		  = local4.
		System.Int32 127 = 127
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.
		  = local4.


