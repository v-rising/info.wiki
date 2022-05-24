Type: ProjectM.UI.ServantInventorySubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.ServantInventorySubMenu/BasicPerkInfo
		ProjectM.UI.ServantInventorySubMenu/MenuSettings
		ProjectM.UI.ServantInventorySubMenu/Conf
		ProjectM.UI.ServantInventorySubMenu/<>c

	Field: AbilityTooltip
		Type: ProjectM.UI.AbilityTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x150
		Has Default: False

	Field: InjuryDescriptionColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x158
		Has Default: False

	Field: Portrait
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x168
		Has Default: False

	Field: UnitInfo_Parent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x170
		Has Default: False

	Field: UnitInfo_UnitName
		Type: LocalizedText
		Offset in Defining Type: 0x178
		Has Default: False

	Field: UnitInfo_ServantName
		Type: LocalizedText
		Offset in Defining Type: 0x180
		Has Default: False

	Field: UnitInfo_EditNameButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x188
		Has Default: False

	Field: Profficiency
		Type: LocalizedText
		Offset in Defining Type: 0x190
		Has Default: False

	Field: PowerLevel
		Type: LocalizedText
		Offset in Defining Type: 0x198
		Has Default: False

	Field: GearLevel
		Type: LocalizedText
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: StatsInfo_Power
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: StatsInfo_Proficiency
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: StatsInfo_GearLevel
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: PerkInfo_Parent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: PerkInfo_BloodType
		Type: ProjectM.UI.ServantInventorySubMenu/BasicPerkInfo
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: PerkInfo_Faction
		Type: ProjectM.UI.ServantInventorySubMenu/BasicPerkInfo
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: PerkHover_BloodType
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: PerkHover_Faction
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: Label_Status
		Type: LocalizedText
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: Hover_Status
		Type: GridSelectionEntry
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: NameServant_Parent
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: NameServant_InputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x200
		Has Default: False

	Field: NameServant_InputFieldError
		Type: LocalizedText
		Offset in Defining Type: 0x208
		Has Default: False

	Field: ChangeNamePopupPrefab
		Type: ProjectM.UI.ServantCoffinstationSubMenu_ChangeNamePopup
		Offset in Defining Type: 0x210
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x218
		Has Default: False

	Field: TooltipAnchor_Gear
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x220
		Has Default: False

	Field: TooltipAnchor_Inventory
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x228
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x230
		Has Default: False

	Field: InputBlocker
		Type: ProjectM.UI.BlockerArea
		Offset in Defining Type: 0x238
		Has Default: False

	Field: InventoryShared
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x240
		Has Default: False

	Field: LKey_InvalidInput_AllSpaces
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x248
		Has Default: False

	Field: LKey_Proficiency
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x258
		Has Default: False

	Field: LKey_ProficiencyDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x268
		Has Default: False

	Field: LKey_Power
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x278
		Has Default: False

	Field: LKey_PowerDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x288
		Has Default: False

	Field: LKey_GearLevel
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x298
		Has Default: False

	Field: LKey_GearLevelDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2A8
		Has Default: False

	Field: LKey_DontStack
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2B8
		Has Default: False

	Field: LKey_NormalStatus
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2C8
		Has Default: False

	Field: LKey_InjuredHeader
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x2D8
		Has Default: False

	Field: InventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x2E8
		Has Default: False

	Field: ArmorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x2F0
		Has Default: False

	Field: GrimoireSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x2F8
		Has Default: False

	Field: WeaponSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x300
		Has Default: False

	Field: PreInstantiatedEquipmentEntries
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry>
		Offset in Defining Type: 0x308
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x310
		Has Default: False

	Field: EquipmentItemsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x318
		Has Default: False

	Field: ArmorParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x320
		Has Default: False

	Field: GrimoireParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x328
		Has Default: False

	Field: WeaponParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x330
		Has Default: False

	Field: Sprite_Chest
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x338
		Has Default: False

	Field: Sprite_Legs
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x340
		Has Default: False

	Field: Sprite_Feet
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x348
		Has Default: False

	Field: Sprite_Weapon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x350
		Has Default: False

	Field: Sprite_Grimoire
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x358
		Has Default: False

	Field: Sprite_Gloves
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x360
		Has Default: False

	Field: DropSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x368
		Has Default: False

	Field: TakeAllButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x378
		Has Default: False

	Field: OpenTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x380
		Has Default: False

	Field: TagEditPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x388
		Has Default: False

	Field: CloseTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x390
		Has Default: False

	Field: SaveTagButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x398
		Has Default: False

	Field: TagEditInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x3A0
		Has Default: False

	Field: _InventoryContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x3A8
		Has Default: False

	Field: _ManagedMissionInjureDataAsset
		Type: ProjectM.ManagedMissionInjureDataAsset
		Offset in Defining Type: 0x3B0
		Has Default: False

	Field: _Settings
		Type: ProjectM.UI.ServantInventorySubMenu/MenuSettings
		Offset in Defining Type: 0x3B8
		Has Default: False

	Method: AnyInputFieldFocused:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x030B9620
		Ram Offset 0x1830ba820
		Virtual Method Slot: 65535

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030BAEB0
		Ram Offset 0x1830bc0b0
		Virtual Method Slot: 4

	Method: StartRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030BAD40
		Ram Offset 0x1830bbf40
		Virtual Method Slot: 65535

	Method: GetDefaultSettings:
		Accessibility: Private
		Return Type: ProjectM.UI.ServantInventorySubMenu/MenuSettings
		File Offset 0x030B9650
		Ram Offset 0x1830ba850
		Virtual Method Slot: 65535

	Method: get_Settings:
		Accessibility: Public
		Return Type: ProjectM.UI.ServantInventorySubMenu/MenuSettings
		File Offset 0x030BB7B0
		Ram Offset 0x1830bc9b0
		Virtual Method Slot: 65535

	Method: InitSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B9FB0
		Ram Offset 0x1830bb1b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: useItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 1:
			Name: transferItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 2:
			Name: splitItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 3:
			Name: repairItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 4:
			Name: dropItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 5:
			Name: unEquipItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 6:
			Name: initStandardDrag
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 7:
			Name: getLocalUser
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 8:
			Name: getLocalInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 9:
			Name: getRemoteInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
	Method: InitSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B9F40
		Ram Offset 0x1830bb140
		Virtual Method Slot: 65535

		Parameter 0:
			Name: enableUseItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 1:
			Name: enableSplitItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: enableRepairItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 3:
			Name: enableDropItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 4:
			Name: enableUnEquipItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 5:
			Name: enableStartCraft
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 6:
			Name: enableCancelCraft
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 7:
			Name: enableDragInventory
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 8:
			Name: enableDragEquipment
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 9:
			Name: localInventoryEntity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 10:
			Name: remoteInventoryEntity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 11:
			Name: getLocalUser
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
	Method: OnUpdateFromParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030BA370
		Ram Offset 0x1830bb570
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayerEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 5:
			Name: localizationKeys
			Type: ProjectM.UI.InventoryLocalizationKeys
			Default Value: 
	Method: GetInjury:
		Accessibility: Assembly
		Return Type: ProjectM.ManagedMissionInjureDataAsset
		File Offset 0x030B96F0
		Ram Offset 0x1830ba8f0
		Virtual Method Slot: 65535

	Method: AddContexAndTooltipToEquippedSlot:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x030B9360
		Ram Offset 0x1830ba560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: localPlayerEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: localUserEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 4:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 5:
			Name: localizationKeys
			Type: ProjectM.UI.InventoryLocalizationKeys
			Default Value: 
		Parameter 6:
			Name: gearTooltipPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 7:
			Name: hoveredItem
			Type: ItemGridSelectionEntry
			Default Value: 
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030B9700
		Ram Offset 0x1830ba900
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
		Parameter 2:
			Name: getItemDataQuery
			Type: Unity.Entities.EntityQuery
			Default Value: 
		Parameter 3:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x030BA220
		Ram Offset 0x1830bb420
		Virtual Method Slot: 65535

	Method: IsAnySlotHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x030BA150
		Ram Offset 0x1830bb350
		Virtual Method Slot: 65535

	Method: SetStoredInjury:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x030BAD30
		Ram Offset 0x1830bbf30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: injury
			Type: ProjectM.ManagedMissionInjureDataAsset
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x030BB730
		Ram Offset 0x1830bc930
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__70_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030BB470
		Ram Offset 0x1830bc670
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__70_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030BB520
		Ram Offset 0x1830bc720
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__70_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030BB5D0
		Ram Offset 0x1830bc7d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__70_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x030BB680
		Ram Offset 0x1830bc880
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 