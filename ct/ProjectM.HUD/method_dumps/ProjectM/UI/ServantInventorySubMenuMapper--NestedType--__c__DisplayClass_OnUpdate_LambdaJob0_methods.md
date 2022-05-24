Type: <>c__DisplayClass_OnUpdate_LambdaJob0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void OriginalLambdaBody(Unity.Entities.Entity menuEntity, ProjectM.UI.ServantInventorySubMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		ulong local5 = 0

		[instruction error - managed method being called is null]

		Unity.Entities.EntityManager entityManager = .EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)

		if (boolean != False)

		    Unity.Entities.EntityManager entityManager2 = .EntityManager

		    ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget componentData = .GetComponentData<ProjectM.UI.ServantInventorySubMenuMapper/ServantMenuTarget>(menuEntity) //(Entity entity)
		endif
        
		ulong local12 = 0

		[instruction error - managed method being called is null]

		[instruction error - managed method being called is null]

		if (boolean != False)
            goto INSN_181B4C73C
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		local3.Clear()

		Unity.Entities.EntityManager entityManager3 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		ItemGridSelectionEntry.CreateInventorySlotDatas()
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = menu.InventorySelectionGroup
		//UNKNOWN CLASS OFFSET READ HERE

		inventorySelectionGroup.Refresh()
		//UNKNOWN CLASS OFFSET READ HERE

		System.Int32 itemCount = .GetItemCount()

		if (menu.ArmorSelectionGroup == local4)
            goto INSN_181B4BA33
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		.Clear()

		Unity.Entities.EntityManager entityManager4 = .EntityManager

		System.Boolean boolean2 = .Exists(local3) //(Entity entity)

		if (boolean2 == False)
            goto INSN_181B4BA04
        endif

		Unity.Entities.EntityManager entityManager5 = .EntityManager

		ProjectM.ServantEquipment componentData2 = .GetComponentData<ProjectM.ServantEquipment>()

		Unity.Entities.EntityManager entityManager6 = .EntityManager
		UnityEngine.Sprite sprite_Chest = menu.Sprite_Chest
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		Unity.Entities.EntityManager entityManager7 = .EntityManager
		UnityEngine.Sprite sprite_Legs = menu.Sprite_Legs
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		Unity.Entities.EntityManager entityManager8 = .EntityManager
		UnityEngine.Sprite sprite_Feet = menu.Sprite_Feet
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		Unity.Entities.EntityManager entityManager9 = .EntityManager
		UnityEngine.Sprite sprite_Gloves = menu.Sprite_Gloves
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		INSN_181B4BA04:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup = menu.ArmorSelectionGroup
		//UNKNOWN CLASS OFFSET READ HERE

		armorSelectionGroup.Refresh()

		INSN_181B4BA33:

		if (menu.GrimoireSelectionGroup == local4)
            goto INSN_181B4BB82
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		armorSelectionGroup.Clear()

		Unity.Entities.EntityManager entityManager10 = .EntityManager

		System.Boolean boolean3 = .Exists(local3) //(Entity entity)

		if (boolean3 == False)
            goto INSN_181B4BB53
        endif

		Unity.Entities.EntityManager entityManager11 = .EntityManager

		ProjectM.ServantEquipment componentData3 = .GetComponentData<ProjectM.ServantEquipment>()

		Unity.Entities.EntityManager entityManager12 = .EntityManager
		UnityEngine.Sprite sprite_Grimoire = menu.Sprite_Grimoire
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		INSN_181B4BB53:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup = menu.GrimoireSelectionGroup
		//UNKNOWN CLASS OFFSET READ HERE

		grimoireSelectionGroup.Refresh()

		INSN_181B4BB82:

		if (menu.WeaponSelectionGroup == local4)
            goto INSN_181B4BCD6
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		grimoireSelectionGroup.Clear()

		Unity.Entities.EntityManager entityManager13 = .EntityManager

		System.Boolean boolean4 = .Exists(local3) //(Entity entity)

		if (boolean4 == False)
            goto INSN_181B4BCA7
        endif

		Unity.Entities.EntityManager entityManager14 = .EntityManager

		ProjectM.ServantEquipment componentData4 = .GetComponentData<ProjectM.ServantEquipment>()

		Unity.Entities.EntityManager entityManager15 = .EntityManager
		UnityEngine.Sprite sprite_Weapon = menu.Sprite_Weapon
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.UI.ServantInventorySubMenuMapper.TryAddEquipmentItem()

		INSN_181B4BCA7:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup = menu.WeaponSelectionGroup
		//UNKNOWN CLASS OFFSET READ HERE

		weaponSelectionGroup.Refresh()

		INSN_181B4BCD6:
		ProjectM.UI.SimpleStunButton takeAllButton = menu.TakeAllButton
		ulong local95 = 0

		System.Boolean boolean5 = UnityEngine.Object.op_Inequality(takeAllButton, local95) //(Object x, Object y)

		if (boolean5 == False)
            goto INSN_181B4BD29
        endif
		ProjectM.UI.SimpleStunButton takeAllButton2 = menu.TakeAllButton
		System.Boolean local98 = itemCount > 0

		takeAllButton2.interactable = local98

		INSN_181B4BD29:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> armorSelectionGroup2 = menu.ArmorSelectionGroup

		if (armorSelectionGroup2 == 0)
            goto INSN_181B4BD54
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		armorSelectionGroup2.Refresh()

		INSN_181B4BD54:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> grimoireSelectionGroup2 = menu.GrimoireSelectionGroup

		if (grimoireSelectionGroup2 == 0)
            goto INSN_181B4BD7F
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		grimoireSelectionGroup2.Refresh()

		INSN_181B4BD7F:
		ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> weaponSelectionGroup2 = menu.WeaponSelectionGroup

		if (weaponSelectionGroup2 == 0)
            goto INSN_181B4BDAA
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		weaponSelectionGroup2.Refresh()

		INSN_181B4BDAA:
		Unity.Entities.Entity fromUnitPrefab = this.fromUnitPrefab

		System.Boolean boolean6 = .TryGetServantPortraitData(fromUnitPrefab, local4) //(Entity entity, ServantPortraitData& result)
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.GameObject gameObject = .gameObject

		StunShared.UI.UIHelper.SetActive(gameObject, boolean6) //(GameObject gameObject, Boolean isActive)

		if (boolean6 == False)
            goto INSN_181B4BEA9
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		  = boolean6.

		UnityEngine.Color white = UnityEngine.Color.white

		System.Boolean boolean7 = boolean6.Equals()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local4.

		.sprite = local4

		INSN_181B4BEA9:
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean8 = ProjectM.UI.InputFieldValidation.Validate()
		boolean6 = boolean8

		if (boolean8 != False)
            goto INSN_181B4BF3F
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		.Set()

		INSN_181B4BF3F:
		//UNKNOWN CLASS OFFSET READ HERE
		System.Boolean local122 = boolean6 == False

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		//UNKNOWN CLASS OFFSET READ HERE

		[instruction error - managed method being called is null]
		//UNKNOWN CLASS OFFSET READ HERE

		StunShared.UI.UIHelper.SetActive<LocalizedText>()
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.GameObject gameObject2 = .gameObject
		System.Int64 local129 = 1

		StunShared.UI.UIHelper.SetActive(gameObject2, local129) //(GameObject gameObject, Boolean isActive)
		//UNKNOWN CLASS OFFSET READ HERE

		System.String string = .ToString()

		.ForceSet(string) //(String text)
		//UNKNOWN CLASS OFFSET READ HERE

		System.Boolean boolean9 = .TryGetUnitName()

		if (boolean9 != False)
            goto INSN_181B4C0A4
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		  = boolean9.

		.ForceSet("") //(String text)

		INSN_181B4C0A4:
		//UNKNOWN CLASS OFFSET READ HERE
		  = boolean9.
		ulong local136 = 0

		.Set()
		Unity.Entities.Entity fromUnitPrefab2 = this.fromUnitPrefab

		System.Boolean boolean10 = .TryFindBloodTypePerk(fromUnitPrefab2, local136) //(Entity unitEntity, ManagedPerkData& result)
		Unity.Entities.Entity fromUnitPrefab3 = this.fromUnitPrefab
		ulong local142 = 0

		System.Boolean boolean11 = .TryFindFactionPerk(fromUnitPrefab3, local136) //(Entity unitEntity, ManagedPerkData& result)
		//UNKNOWN CLASS OFFSET READ HERE
		  = local142.

		.SetBasicPerkInfo()
		//UNKNOWN CLASS OFFSET READ HERE
		  = local142.
		boolean10 = boolean11

		.SetBasicPerkInfo()

		if (constant227 <= 0)
            goto INSN_181B4C514
        endif
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ManagedDataRegistry managedDataRegistry = .ManagedDataRegistry
		ProjectM.PrefabGUID injury = this.station.Injury

		System.Boolean boolean12 = .TryGet<ProjectM.ManagedMissionInjureDataAsset>(injury, local4) //(PrefabGUID prefabGUID, T& component)

		if (boolean12 == False)
            goto INSN_181B4C514
        endif
		//UNKNOWN CLASS OFFSET READ HERE
		  = injury.
		 += 24

		StunLocalization.LocalizedString localizedString = .BuildTimeString()
		//UNKNOWN CLASS OFFSET READ HERE
		  = localizedString.
		  = localizedString.

		.SetColor()
		//UNKNOWN CLASS OFFSET READ HERE
		System.Int64 local152 = 6
		System.String[] local153 = new System.String[6]
		//UNKNOWN CLASS OFFSET READ HERE

		System.String string2 = .ToString()

		if (string2 == 0)
            goto INSN_181B4C352
        endif

		if (string2 == 0)
            goto INSN_181B4C781
        endif

		INSN_181B4C352:
		local153[0] = string2

		if ("
        " == 0)
            goto INSN_181B4C396
        endif

		if ("
        " == 0)
            goto INSN_181B4C7A1
        endif

		INSN_181B4C396:
		local153[1] = "
        "
		  = local4.

		System.String string3 = StunLocalization.Localization.Get()

		if (string3 == 0)
            goto INSN_181B4C3F5
        endif

		if (string3 == 0)
            goto INSN_181B4C7C1
        endif

		INSN_181B4C3F5:
		local153[2] = string3

		if (" 
         (" == 0)
            goto INSN_181B4C439
        endif

		if (" 
         (" == 0)
            goto INSN_181B4C7E1
        endif

		INSN_181B4C439:
		local153[3] = " 
         ("

		if (string3 == 0)
            goto INSN_181B4C473
        endif

		if (" 
         (" == 0)
            goto INSN_181B4C801
        endif

		INSN_181B4C473:
		local153[4] = string3

		if (")" == 0)
            goto INSN_181B4C4B7
        endif

		if (")" == 0)
            goto INSN_181B4C821
        endif

		INSN_181B4C4B7:
		local153[5] = ")"

		System.String string4 = System.String.Concat(local153) //(String[] values)

		local4.ForceSet(string4) //(String text)
		//UNKNOWN CLASS OFFSET READ HERE

		INSN_181B4C514:
		//UNKNOWN CLASS OFFSET READ HERE
		  = string4.
		  = string4.

		.Set()
		//UNKNOWN CLASS OFFSET READ HERE

		UnityEngine.Color white2 = UnityEngine.Color.white

		local153.SetColor()
		//UNKNOWN CLASS OFFSET READ HERE
		 += 944

		Unity.Entities.EntityManager entityManager16 = .EntityManager
		//UNKNOWN CLASS OFFSET READ HERE

		ProjectM.ServantPower componentData5 = .GetComponentData<ProjectM.ServantPower>()
		LocalizedText gearLevel = menu.GearLevel
		System.Single gearProfficiency = componentData5.GearProfficiency

		System.String string5 = .ToString("N0") //(String format)

		StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()

		gearLevel.SetKeyValue()
		LocalizedText profficiency = menu.Profficiency
		System.Single local184 = gearProfficiency * 100

		System.Int32 int32 = UnityEngine.Mathf.RoundToInt(local184) //(Single f)

		System.String string6 = gearLevel.ToString()

		System.String string7 = System.String.Concat(string6, "%") //(String str0, String str1)

		profficiency.ForceSet(string7) //(String text)
		LocalizedText powerLevel = menu.PowerLevel

		System.Single totalPower = .GetTotalPower()

		System.Int32 int322 = UnityEngine.Mathf.RoundToInt(totalPower) //(Single f)

		System.String string8 = .ToString()

		powerLevel.ForceSet(string8) //(String text)

		INSN_181B4C73C:
		return
		throw new System.NullReferenceException()

		INSN_181B4C781:

		INSN_181B4C7A1:

		INSN_181B4C7C1:

		INSN_181B4C7E1:

		INSN_181B4C801:

		INSN_181B4C821:



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ReadFromDisplayClass(ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass25_0& displayClass)
		this.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = displayClass.gameDataSystem
		this.gameDataSystem = gameDataSystem
		ProjectM.ServantCoffinstation station = displayClass.station
		Unity.Entities.Entity fromUnitPrefab = displayClass.fromUnitPrefab
		System.Single convertionProgress = displayClass.station.ConvertionProgress
		this.fromUnitPrefab = fromUnitPrefab
		System.Double serverTime = displayClass.serverTime
		this.station = station
		this.serverTime = serverTime
		  = displayClass.
		this.station.ConvertionProgress = convertionProgress
		System.Byte byte0010 = displayClass.station.ServantName.bytes.offset0016.byte0010
		this. = station
		System.Byte byte00102 = displayClass.station.ServantName.bytes.offset0032.byte0010
		this.station.ServantName.bytes.offset0016.byte0010 = byte0010
		System.Byte byte0058 = displayClass.station.ServantName.bytes.byte0058
		this.station.ServantName.bytes.offset0032.byte0010 = byte00102
		System.Double recuperateEndTime = displayClass.station.RecuperateEndTime
		this.station.ServantName.bytes.byte0058 = byte0058
		this.station.RecuperateEndTime = recuperateEndTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void WriteToDisplayClass(ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass25_0& displayClass)
		displayClass.<>4__this = constant1
		ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem
		displayClass.gameDataSystem = gameDataSystem
		ProjectM.ServantCoffinstation station = this.station
		Unity.Entities.Entity fromUnitPrefab = this.fromUnitPrefab
		System.Single convertionProgress = this.station.ConvertionProgress
		displayClass.fromUnitPrefab = fromUnitPrefab
		System.Double serverTime = this.serverTime
		displayClass.station = station
		displayClass.serverTime = serverTime
		  = this.
		displayClass.station.ConvertionProgress = convertionProgress
		System.Byte byte0010 = this.station.ServantName.bytes.offset0016.byte0010
		displayClass. = station
		System.Byte byte00102 = this.station.ServantName.bytes.offset0032.byte0010
		displayClass.station.ServantName.bytes.offset0016.byte0010 = byte0010
		System.Byte byte0058 = this.station.ServantName.bytes.byte0058
		displayClass.station.ServantName.bytes.offset0032.byte0010 = byte00102
		System.Double recuperateEndTime = this.station.RecuperateEndTime
		displayClass.station.ServantName.bytes.byte0058 = byte0058
		displayClass.station.RecuperateEndTime = recuperateEndTime
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void Execute(Unity.Entities.ArchetypeChunk chunk, System.Int32 chunkIndex, System.Int32 firstEntityIndex)
		firstEntityIndex = chunkIndex

		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes runtimes = this.PrepareToExecuteOnEntitiesInMethod()
		  = runtimes.
		this._runtimes = local7

		this.IterateEntities()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void IterateEntities(Unity.Entities.ArchetypeChunk& chunk, ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0/LambdaParameterValueProviders/Runtimes& runtimes)

		System.Int32 count = chunk.Count
		ulong local5 = 0

		if (count > 0)

		    Unity.Entities.Entity entity = runtimes.For(local5) //(Int32 i)

		    ProjectM.UI.ServantInventorySubMenu servantInventorySubMenu = .For(local5) //(Int32 i)

		    this.OriginalLambdaBody()
		    local5 += 1
		endif
        
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	System.Void ScheduleTimeInitialize(ProjectM.UI.ServantInventorySubMenuMapper componentSystem, ProjectM.UI.ServantInventorySubMenuMapper/<>c__DisplayClass25_0& displayClass)

		.ScheduleTimeInitialize(componentSystem) //(ServantInventorySubMenuMapper componentSystem)

		this.ReadFromDisplayClass(displayClass) //(<>c__DisplayClass25_0& displayClass)
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0
	static System.Void RunWithoutJobSystem(Unity.Entities.ArchetypeChunkIterator* archetypeChunkIterator, System.Void* jobData)

		ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0 <>c__DisplayClass_OnUpdate_LambdaJob0 = Unity.Collections.LowLevel.Unsafe.UnsafeUtility.AsRef<ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>(jobData) //(Void* ptr)

		Unity.Entities.JobChunkExtensions.RunWithoutJobs<ProjectM.UI.ServantInventorySubMenuMapper/ProjectM.UI.<>c__DisplayClass_OnUpdate_LambdaJob0>()
		return


