Type: ProjectM.UI.MountSubMenu:
	Base Class: 
		ProjectM.UI.HUDMenu

	Interfaces:
		StunShared.UI.IInitializeableUI

	Nested Types:
		ProjectM.UI.MountSubMenu/MenuSettings
		ProjectM.UI.MountSubMenu/MenuTabs
		ProjectM.UI.MountSubMenu/Conf
		ProjectM.UI.MountSubMenu/<>c

	Field: TimeKeys
		Type: ProjectM.UI.LocalizationTimeKeys
		Offset in Defining Type: 0x70
		Has Default: False

	Field: LocalizedTime
		Type: ProjectM.UI.LocalizedTimeBuilder
		Offset in Defining Type: 0x78
		Has Default: False

	Field: FakeTooltip
		Type: ProjectM.UI.FakeTooltip
		Offset in Defining Type: 0x148
		Has Default: False

	Field: WaterTimeKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x150
		Has Default: False

	Field: OutOfWaterKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x160
		Has Default: False

	Field: DefaultWaterColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x170
		Has Default: False

	Field: DefaultProgressSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x180
		Has Default: False

	Field: OutOfWaterColor
		Type: UnityEngine.Color
		Offset in Defining Type: 0x188
		Has Default: False

	Field: OutOfWaterProgressSprite
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x198
		Has Default: False

	Field: HeaderText
		Type: LocalizedText
		Offset in Defining Type: 0x1A0
		Has Default: False

	Field: MaxSpeedText
		Type: LocalizedText
		Offset in Defining Type: 0x1A8
		Has Default: False

	Field: RotationSpeedText
		Type: LocalizedText
		Offset in Defining Type: 0x1B0
		Has Default: False

	Field: AccelerationText
		Type: LocalizedText
		Offset in Defining Type: 0x1B8
		Has Default: False

	Field: WaterTimerText
		Type: LocalizedText
		Offset in Defining Type: 0x1C0
		Has Default: False

	Field: WaterTimerFill
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x1C8
		Has Default: False

	Field: TooltipAnchor_Gear
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x1D0
		Has Default: False

	Field: TooltipAnchor_Inventory
		Type: UnityEngine.Transform
		Offset in Defining Type: 0x1D8
		Has Default: False

	Field: ControllerInputContexts
		Type: ProjectM.UI.InputContextsCollection
		Offset in Defining Type: 0x1E0
		Has Default: False

	Field: InputBlocker
		Type: ProjectM.UI.BlockerArea
		Offset in Defining Type: 0x1E8
		Has Default: False

	Field: InventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x1F0
		Has Default: False

	Field: ContainerParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x1F8
		Has Default: False

	Field: FeedInventorySelectionGroup
		Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry,ItemGridSelectionEntry/Data>
		Offset in Defining Type: 0x200
		Has Default: False

	Field: FeedContainerParent
		Type: UnityEngine.UI.GridLayoutGroup
		Offset in Defining Type: 0x208
		Has Default: False

	Field: ItemEntryPrefab
		Type: ItemGridSelectionEntry
		Offset in Defining Type: 0x210
		Has Default: False

	Field: OpenTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x218
		Has Default: False

	Field: TagEditPopupNode
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x220
		Has Default: False

	Field: CloseTagEditButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x228
		Has Default: False

	Field: SaveTagButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x230
		Has Default: False

	Field: TagEditInputField
		Type: TMPro.TMP_InputField
		Offset in Defining Type: 0x238
		Has Default: False

	Field: TagStatus
		Type: LocalizedText
		Offset in Defining Type: 0x240
		Has Default: False

	Field: TagRandomButton
		Type: ProjectM.UI.SimpleStunButton
		Offset in Defining Type: 0x248
		Has Default: False

	Field: _InventoryContextEntriesCache
		Type: System.Collections.Generic.List`1<InputContextEntry/Data>
		Offset in Defining Type: 0x250
		Has Default: False

	Field: _Settings
		Type: ProjectM.UI.MountSubMenu/MenuSettings
		Offset in Defining Type: 0x258
		Has Default: False

	Field: RandomHorseNames
		Type: UnityEngine.TextAsset
		Offset in Defining Type: 0x288
		Has Default: False

	Field: RandomLocalizationKeys
		Type: RandomLocalizationKeys
		Offset in Defining Type: 0x290
		Has Default: False

	Method: StunShared.UI.IInitializeableUI.InitializeUI:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082BF40
		Ram Offset 0x18082cb40
		Virtual Method Slot: 4

	Method: GetDefaultSettings:
		Accessibility: Private
		Return Type: ProjectM.UI.MountSubMenu/MenuSettings
		File Offset 0x0082B280
		Ram Offset 0x18082be80
		Virtual Method Slot: 65535

	Method: get_Settings:
		Accessibility: Public
		Return Type: ProjectM.UI.MountSubMenu/MenuSettings
		File Offset 0x0082C410
		Ram Offset 0x18082d010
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
		File Offset 0x0082B6C0
		Ram Offset 0x18082c2c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: transferItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 1:
			Name: splitItemFlag
			Type: System.Nullable`1<ProjectM.InputFlag>
			Default Value: 
		Parameter 2:
			Name: getLocalInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 3:
			Name: getRemoteInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
		Parameter 4:
			Name: getFeedInventory
			Type: System.Func`1<Unity.Entities.Entity>
			Default Value: 
	Method: OnUpdateFromParent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082B8E0
		Ram Offset 0x18082c4e0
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
	Method: HandleInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082B2F0
		Ram Offset 0x18082bef0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
	Method: HandleInventoryInput:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082B550
		Ram Offset 0x18082c150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventory
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: selectionGroup
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 2:
			Name: inputState
			Type: ProjectM.InputState
			Default Value: 
		Parameter 3:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
	Method: _OnDisabled:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0082C370
		Ram Offset 0x18082cf70
		Virtual Method Slot: 8

	Method: IsHovered:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x0082B800
		Ram Offset 0x18082c400
		Virtual Method Slot: 65535

	Method: IsAnySlotHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x0082B7A0
		Ram Offset 0x18082c3a0
		Virtual Method Slot: 65535

	Method: IsAnyButtonHovered:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x004B2990
		Ram Offset 0x1804b3590
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0082C390
		Ram Offset 0x18082cf90
		Virtual Method Slot: 65535

	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__32_0:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082C2C0
		Ram Offset 0x18082cec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
	Method: <StunShared.UI.IInitializeableUI.InitializeUI>b__32_1:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0082C2C0
		Ram Offset 0x18082cec0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 