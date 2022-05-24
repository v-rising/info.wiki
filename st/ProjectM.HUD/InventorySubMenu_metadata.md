Type: ProjectM.UI.InventorySubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.InventorySubMenu/MenuSettings
		ProjectM.UI.InventorySubMenu/MenuTabs
		ProjectM.UI.InventorySubMenu/Conf
		ProjectM.UI.InventorySubMenu/<>c__DisplayClass65_0
		ProjectM.UI.InventorySubMenu/<>c

	Static Field: _TimeBeforeInAnimation
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: True
		Default Value: 0.05

	Static Field: _TimeLastClosed
		Type: System.Double
		Offset in Defining Type: 0x0
		Has Default: False

	Field: AbilityTooltip
		Type: ProjectM.UI.AbilityTooltip
		Offset in Defining Type: 0x70
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x78
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x80
		Has Default: False

	Field: LKey_Salvageable
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x88
		Has Default: False

	Field: TooltipAnchor_Gear
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x98
		Has Default: False

	Field: TooltipAnchor_Inventory
		Type: UnityEngine.Transform
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: InputBlocker
		Type: ProjectM.UI.BlockerArea
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: TutorialHelper_Crafting
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: BurnContainerUI
		Type: ProjectM.UI.BurnContainer
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: TabButtons
		Type: ProjectM.UI.SimpleStunButton[]
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: Tabs
		Type: UnityEngine.RectTransform[]
		Offset in Defining Type: 0xD0
		Has Default: False

	Field: InventoryShared
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: InventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: ArmorSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: GrimoireSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: HeadSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: CloakSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x100
		Has Default: False

	Field: PreInstantiatedEquipmentEntries
		Type: System.Collections.Generic.List`1<ItemGridSelectionEntry>
		Offset in Defining Type: 0x108
		Has Default: False

	Field: AttributesSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ProjectM.UI.CharacterAttributeEntry,ProjectM.UI.CharacterAttributeEntry/Data>
		Offset in Defining Type: 0x110
		Has Default: False

	Field: PreInstantiatedAttributeEntries
		Type: System.Collections.Generic.List`1<ProjectM.UI.CharacterAttributeEntry>
		Offset in Defining Type: 0x118
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x120
		Has Default: False

	Field: AttributeEntryPrefab
		Type: ProjectM.UI.CharacterAttributeEntry
		Offset in Defining Type: 0x128
		Has Default: False

	Field: EquipmentItemsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x130
		Has Default: False

	Field: ShowActionKeys
		Type: System.Boolean
		Offset in Defining Type: 0x138
		Has Default: False

	Field: ArmorParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x140
		Has Default: False

	Field: CloakParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x148
		Has Default: False

	Field: HeadParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x150
		Has Default: False

	Field: GrimoireParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x158
		Has Default: False

	Field: AttributesParent
		Type: UnityEngine.UI.VerticalLayoutGroup
		Offset in Defining Type: 0x160
		Has Default: False

	Field: AttributeKeys
		Type: ProjectM.UI.AttributeKeysSetting
		Offset in Defining Type: 0x168
		Has Default: False

	Field: Sprite_Head
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x170
		Has Default: False

	Field: Sprite_Chest
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x178
		Has Default: False

	Field: Sprite_Legs
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x180
		Has Default: False

	Field: Sprite_Feet
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x188
		Has Default: False

	Field: Sprite_Weapon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x190
		Has Default: False

	Field: Sprite_Grimoire
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x198
		Has Default: False

	Field: Sprite_Cloak
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: Sprite_Gloves
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: DropSound
		Type: Stunlock.Fmod.FmodEvent
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: _SalvageList
		Type: System.Collections.Generic.List`1<CostData>
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: LKey_MissingKnowledge
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: RecipesGridSelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<WorkstationRecipeGridSelectionEntry,WorkstationRecipeGridSelectionEntry/Data>
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: RecipesParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: RecipeEntryPrefab
		Type: WorkstationRecipeGridSelectionEntry
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: CraftingInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: CraftingItemsParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: TakeAllButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x200
		Has Default: False

	Field: SortButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x208
		Has Default: False

	Field: SmartMergeButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x210
		Has Default: False

	Field: SelfSortButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x218
		Has Default: False

	Field: OpenTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x220
		Has Default: False

	Field: TagEditPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x228
		Has Default: False

	Field: CloseTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x230
		Has Default: False

	Field: SaveTagButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x238
		Has Default: False

	Field: TagEditInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x240
		Has Default: False

	Field: _InventoryContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x248
		Has Default: False

	Field: <CurrentTab>k__BackingField
		Type: System.Int32
		Offset in Defining Type: 0x250
		Has Default: False

	Field: _Settings
		Type: ProjectM.UI.InventorySubMenu/MenuSettings
		Offset in Defining Type: 0x258
		Has Default: False

	Method: get_CurrentTab:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x00CC7FD0
		Ram Offset 0x180cc8bd0
		Virtual Method Slot: 65535

	Method: set_CurrentTab:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC8040
		Ram Offset 0x180cc8c40
		Virtual Method Slot: 65535

		Parameter 0:
			Name: value
			Type: System.Int32
			Default Value: 
	Method: _ResetInAnimation:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC7E50
		Ram Offset 0x180cc8a50
		Virtual Method Slot: 6

	Method: _OnDisabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00CC7E10
		Ram Offset 0x180cc8a10
		Virtual Method Slot: 8

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC6F30
		Ram Offset 0x180cc7b30
		Virtual Method Slot: 4

	Method: StartRunning:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC6D00
		Ram Offset 0x180cc7900
		Virtual Method Slot: 65535

	Method: OnTabChanged:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC53D0
		Ram Offset 0x180cc5fd0
		Virtual Method Slot: 65535

	Method: GetDefaultSettings:
		Accessibility: Private
		Return Type: ProjectM.UI.InventorySubMenu/MenuSettings
		File Offset 0x00CC3BB0
		Ram Offset 0x180cc47b0
		Virtual Method Slot: 65535

	Method: get_Settings:
		Accessibility: Public
		Return Type: ProjectM.UI.InventorySubMenu/MenuSettings
		File Offset 0x00CC7FE0
		Ram Offset 0x180cc8be0
		Virtual Method Slot: 65535

	Method: InitStandardWorkstationSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 65535

	Method: InitSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4D60
		Ram Offset 0x180cc5960
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startTab
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: useItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 2:
			Name: transferItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 3:
			Name: splitItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 4:
			Name: repairItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 5:
			Name: dropItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 6:
			Name: unEquipItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 7:
			Name: startCraftFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 8:
			Name: cancelCraftFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 9:
			Name: initStandardDrag
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 10:
			Name: getLocalUser
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 11:
			Name: getLocalInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 12:
			Name: getRemoteInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
	Method: InitSettings:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC4CB0
		Ram Offset 0x180cc58b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: startTab
			Type: System.Nullable`1<System.Int32>
			Default Value: 
		Parameter 1:
			Name: enableUseItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 2:
			Name: enableSplitItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 3:
			Name: enableRepairItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 4:
			Name: enableDropItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 5:
			Name: enableUnEquipItems
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 6:
			Name: enableStartCraft
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 7:
			Name: enableCancelCraft
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 8:
			Name: enableDragInventory
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 9:
			Name: enableDragEquipment
			Type: System.Nullable`1<System.Boolean>
			Default Value: 
		Parameter 10:
			Name: localInventoryEntity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 11:
			Name: remoteInventoryEntity
			Type: System.Nullable`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 12:
			Name: getLocalUser
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
	Method: OnUpdateFromParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC5460
		Ram Offset 0x180cc6060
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
	Method: AddContexAndTooltipToEquippedSlot:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x00CC3690
		Ram Offset 0x180cc4290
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
		File Offset 0x00CC3C90
		Ram Offset 0x180cc4890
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
		Parameter 4:
			Name: allowTransfer
			Type: System.Boolean
			Default Value: True
	Method: IsCraftingTabOpen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CC5100
		Ram Offset 0x180cc5d00
		Virtual Method Slot: 65535

	Method: IsInventoryTabOpen:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CC5370
		Ram Offset 0x180cc5f70
		Virtual Method Slot: 65535

	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00CC5160
		Ram Offset 0x180cc5d60
		Virtual Method Slot: 65535

	Method: IsAnySlotHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00CC5010
		Ram Offset 0x180cc5c10
		Virtual Method Slot: 65535

	Method: IsAnyButtonHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x00CC4F70
		Ram Offset 0x180cc5b70
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00CC7F50
		Ram Offset 0x180cc8b50
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7960
		Ram Offset 0x180cc8560
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7A20
		Ram Offset 0x180cc8620
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_2:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7AD0
		Ram Offset 0x180cc86d0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_3:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7B80
		Ram Offset 0x180cc8780
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_4:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7C30
		Ram Offset 0x180cc8830
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_5:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7CE0
		Ram Offset 0x180cc88e0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ProjectM.UI.CharacterAttributeEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ProjectM.UI.CharacterAttributeEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__65_6:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00CC7D70
		Ram Offset 0x180cc8970
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: WorkstationRecipeGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: WorkstationRecipeGridSelectionEntry/Data
			Default Value: 