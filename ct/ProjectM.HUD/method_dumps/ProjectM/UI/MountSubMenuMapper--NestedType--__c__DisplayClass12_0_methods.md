Type: <>c__DisplayClass12_0


	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass12_0
	System.Void .ctor()

		base..ctor()
		return



	Generated Pseudocode:

	Declaring Type: ProjectM.UI.MountSubMenuMapper/<>c__DisplayClass12_0
	System.Void <OnUpdate>b__0(Unity.Entities.Entity menuEntity, ProjectM.UI.MountSubMenu menu)
		ulong local3 = 0
		ulong local4 = 0
		System.Int32 96 = 96
		ulong local9 = 0
		ulong local10 = 0
		ulong local11 = 0

		[instruction error - managed method being called is null]
		ProjectM.UI.MountSubMenuMapper <>4__this = this.<>4__this

		Unity.Entities.EntityManager entityManager = <>4__this.EntityManager

		System.Boolean boolean = .HasComponent<ProjectM.UI.MountSubMenuMapper/MountMenuTarget>(menuEntity) //(Entity entity)

		if (boolean != False)
		    ProjectM.UI.MountSubMenuMapper <>4__this2 = this.<>4__this

		    Unity.Entities.EntityManager entityManager2 = <>4__this2.EntityManager

		    ProjectM.UI.MountSubMenuMapper/MountMenuTarget componentData = .GetComponentData<ProjectM.UI.MountSubMenuMapper/MountMenuTarget>()
		    ProjectM.UI.MountSubMenuMapper <>4__this3 = this.<>4__this
		    this.target = local24

		    Unity.Entities.EntityManager entityManager3 = <>4__this3.EntityManager

		    System.Boolean boolean2 = EntityManagerExtensions.TryGetComponentData<ProjectM.MountBuff>()
		    ProjectM.UI.MountSubMenuMapper <>4__this4 = this.<>4__this

		    if (boolean2 == False)

		        Unity.Entities.EntityManager entityManager4 = <>4__this4.EntityManager

		        System.Boolean boolean3 = EntityManagerExtensions.TryGetComponentData<ProjectM.FeedableInventory>()

		        if (boolean3 == False)
                    goto INSN_182821041
                endif
		        ProjectM.UI.MountSubMenuMapper <>4__this5 = this.<>4__this

		        Unity.Entities.EntityManager entityManager5 = <>4__this5.EntityManager

		        System.Boolean boolean4 = EntityManagerExtensions.TryGetComponentData<ProjectM.NameableInteractable>()

		        if (boolean4 != False)
		        endif
                
		        ProjectM.UI.MountSubMenuMapper <>4__this6 = this.<>4__this

		        Unity.Entities.EntityManager entityManager6 = <>4__this6.EntityManager

		        System.Boolean boolean5 = EntityManagerExtensions.TryGetComponentData<ProjectM.Health>()

		        if (boolean5 == False)
                    goto INSN_182821041
                endif

		        [instruction error - managed method being called is null]
		    else

		        Unity.Entities.EntityManager entityManager7 = <>4__this4.EntityManager

		        ProjectM.SpellTarget componentData2 = .GetComponentData<ProjectM.SpellTarget>()
		    endif
            
		    ProjectM.UI.MountSubMenuMapper <>4__this7 = this.<>4__this
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas = <>4__this7._ItemSlotDatas

		    _ItemSlotDatas.Clear()
		    ProjectM.UI.MountSubMenuMapper <>4__this8 = this.<>4__this

		    Unity.Entities.EntityManager entityManager8 = <>4__this8.EntityManager

		    System.Boolean boolean6 = EntityManagerExtensions.TryGetComponentData<ProjectM.FeedableInventory>()

		    if (boolean6 == False)
                goto INSN_182821181
            endif

		    Unity.Entities.Entity syncedEntityOrNull = entityManager8.GetSyncedEntityOrNull()
		    ProjectM.UI.MountSubMenuMapper <>4__this9 = this.<>4__this

		    Unity.Entities.EntityManager entityManager9 = <>4__this9.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this10 = this.<>4__this
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas2 = <>4__this10._ItemSlotDatas
		    ProjectM.GameDataSystem gameDataSystem = this.gameDataSystem

		    ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager9, syncedEntityOrNull, gameDataSystem, _ItemSlotDatas2) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)
		    ProjectM.UI.MountSubMenuMapper <>4__this11 = this.<>4__this

		    Unity.Entities.EntityManager entityManager10 = <>4__this11.EntityManager

		    [instruction error - managed method being called is null]
		    ProjectM.GameDataSystem gameDataSystem2 = this.gameDataSystem

		    System.Boolean boolean7 = entityManager10.TryGetValue()

		    if (boolean7 == False)
                goto INSN_182821181
            endif
		    ProjectM.UI.MountSubMenuMapper <>4__this12 = this.<>4__this

		    Unity.Entities.EntityManager entityManager11 = <>4__this12.EntityManager

		    System.Int32 itemSlots = ProjectM.InventoryUtilities.GetItemSlots(entityManager11, syncedEntityOrNull) //(EntityManager entityManager, Entity inventoryTarget)
		    Unity.Entities.EntityManager local76 = entityManager11 * itemSlots

		    INSN_182821181:
		    ProjectM.UI.MountSubMenuMapper <>4__this13 = this.<>4__this
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> feedInventorySelectionGroup = menu.FeedInventorySelectionGroup
		    ulong local79 = 0
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas3 = <>4__this13._ItemSlotDatas

		    feedInventorySelectionGroup.Refresh(_ItemSlotDatas3, local79) //(List`1 entries, Boolean selectOnMouseDown)
		    ProjectM.UI.MountSubMenuMapper <>4__this14 = this.<>4__this
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas4 = <>4__this14._ItemSlotDatas

		    _ItemSlotDatas4.Clear()
		    ProjectM.UI.MountSubMenuMapper <>4__this15 = this.<>4__this

		    Unity.Entities.EntityManager entityManager12 = <>4__this15.EntityManager
		    ProjectM.UI.MountSubMenuMapper <>4__this16 = this.<>4__this
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas5 = <>4__this16._ItemSlotDatas
		    ProjectM.GameDataSystem gameDataSystem3 = this.gameDataSystem
		    Unity.Entities.Entity target = this.target

		    ItemGridSelectionEntry.CreateInventorySlotDatas(entityManager12, target, gameDataSystem3, _ItemSlotDatas5) //(EntityManager entityManager, Entity inventoryOwner, GameDataSystem gameDataSystem, List`1 output)
		    ProjectM.UI.MountSubMenuMapper <>4__this17 = this.<>4__this
		    ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data> inventorySelectionGroup = menu.InventorySelectionGroup
		    ulong local92 = 0
		    System.Collections.Generic.List`1<ItemGridSelectionEntry/Data> _ItemSlotDatas6 = <>4__this17._ItemSlotDatas

		    inventorySelectionGroup.Refresh(_ItemSlotDatas6, local92) //(List`1 entries, Boolean selectOnMouseDown)
		    LocalizedText waterTimerText = menu.WaterTimerText

		    if (local10 >= local11)
                goto INSN_182821388
            endif
		    System.Int64 local95 = 1
		    StunLocalization.LocalizationKey waterTimeKey = menu.WaterTimeKey
		    StunLocalization.LocalizedKeyValue[] local97 = new StunLocalization.LocalizedKeyValue[1]
		    ProjectM.UI.LocalizationTimeKeys timeKeys = menu.TimeKeys

		    StunLocalization.LocalizedString localizedString = .BuildTimeString()

		    StunLocalization.LocalizedKeyValue localizedKeyValue = StunLocalization.LocalizedKeyValue.Create()
		    local97[0] = constant81
		    local97[0] = local103
		    local97[0] = local104
		    local97[0] = local105

		    waterTimerText.Set(waterTimeKey, local97) //(LocalizationKey localizationKey, LocalizedKeyValue[] keyValues)
		    LocalizedText waterTimerText2 = menu.WaterTimerText
		    UnityEngine.Color defaultWaterColor = menu.DefaultWaterColor

		    waterTimerText2.SetColor(defaultWaterColor) //(Color color)
		    UnityEngine.UI.Image waterTimerFill = menu.WaterTimerFill
		    UnityEngine.Sprite defaultProgressSprite = menu.DefaultProgressSprite

		    waterTimerFill.sprite = defaultProgressSprite
		    UnityEngine.UI.Image waterTimerFill2 = menu.WaterTimerFill

		    waterTimerFill2.fillAmount = local11

		    INSN_182821388:
		    StunLocalization.LocalizationKey outOfWaterKey = menu.OutOfWaterKey

		    waterTimerText.Set(outOfWaterKey) //(LocalizationKey localizationKey)
		    LocalizedText waterTimerText3 = menu.WaterTimerText
		    UnityEngine.Color outOfWaterColor = menu.OutOfWaterColor

		    waterTimerText3.SetColor(outOfWaterColor) //(Color color)
		    UnityEngine.UI.Image waterTimerFill3 = menu.WaterTimerFill

		    waterTimerFill3.set_fillAmount()
		    UnityEngine.UI.Image waterTimerFill4 = menu.WaterTimerFill
		    UnityEngine.Sprite outOfWaterProgressSprite = menu.OutOfWaterProgressSprite

		    waterTimerFill4.sprite = outOfWaterProgressSprite

		    [instruction error - managed method being called is null]

		    if (localizedKeyValue == 0)
                goto INSN_182821480
            endif
		    ProjectM.UI.MountSubMenuMapper <>4__this18 = this.<>4__this

		    Unity.Entities.EntityManager entityManager13 = <>4__this18.EntityManager

		    System.Boolean boolean8 = EntityManagerExtensions.TryGetComponentData<ProjectM.CharacterHUD>()

		    if (boolean8 == False)
                goto INSN_1828214A9
            endif
		    LocalizedText headerText = menu.HeaderText

		    headerText.Set()

		    INSN_182821480:
		    LocalizedText headerText2 = menu.HeaderText

		    System.String string = headerText.ToString()

		    headerText2.ForceSet(string) //(String text)

		    INSN_1828214A9:
		    ProjectM.UI.MountSubMenuMapper <>4__this19 = this.<>4__this

		    Unity.Entities.EntityManager entityManager14 = <>4__this19.EntityManager

		    System.Boolean boolean9 = EntityManagerExtensions.TryGetComponentData<ProjectM.Mountable>()

		    if (boolean9 == False)
                goto INSN_1828216B7
            endif
		    LocalizedText accelerationText = menu.AccelerationText

		    System.String string2 = entityManager14.ToString("N1") //(String format)

		    accelerationText.ForceSet(string2) //(String text)
		    System.Single local144 = outOfWaterColor / 10
		    LocalizedText rotationSpeedText = menu.RotationSpeedText

		    System.String string3 = accelerationText.ToString("N1") //(String format)

		    rotationSpeedText.ForceSet(string3) //(String text)
		    LocalizedText maxSpeedText = menu.MaxSpeedText

		    System.String string4 = .ToString("N1") //(String format)

		    maxSpeedText.ForceSet(string4) //(String text)
		    ProjectM.UI.MountSubMenuMapper <>4__this20 = this.<>4__this

		    UnityEngine.Color gradiantColor = .GetGradiantColor()
		    ProjectM.UI.MountSubMenuMapper <>4__this21 = this.<>4__this

		    UnityEngine.Color gradiantColor2 = .GetGradiantColor()
		    ProjectM.UI.MountSubMenuMapper <>4__this22 = this.<>4__this

		    UnityEngine.Color gradiantColor3 = .GetGradiantColor()
		    LocalizedText accelerationText2 = menu.AccelerationText

		    accelerationText2.SetColor()
		    LocalizedText rotationSpeedText2 = menu.RotationSpeedText

		    rotationSpeedText2.SetColor()
		    LocalizedText maxSpeedText2 = menu.MaxSpeedText

		    maxSpeedText2.SetColor()

		    INSN_1828216B7:
		    TMPro.TMP_InputField tagEditInputField = menu.TagEditInputField
		    System.String m_Text = tagEditInputField.m_Text
		    ulong local174 = 0

		    Project.Shared.ValidNameResult validNameResult = Project.Shared.ValidNameChecker.GetValidNameResult(m_Text, local174) //(String name, ValidNameMode nameMode)
		    RandomLocalizationKeys randomLocalizationKeys = menu.RandomLocalizationKeys
		    LocalizedText tagStatus = menu.TagStatus
		    System.Int32 local179 = validNameResult.value__

		    System.Boolean boolean10 = randomLocalizationKeys.TryGetLocalizationKey()

		    StunShared.UI.UIHelper.SetActive<LocalizedText>(tagStatus, boolean10) //(T behaviour, Boolean isActive)

		    System.Boolean isEmpty = tagStatus.IsEmpty

		    if (isEmpty != False)
                goto INSN_182821762
            endif
		    LocalizedText tagStatus2 = menu.TagStatus

		    tagStatus2.Set(local3) //(LocalizationKey localizationKey)

		    INSN_182821762:
		    return
		    throw new System.NullReferenceException()


