Type: ItemGridSelectionEntry:
	Base Class: 
		GridSelectionEntry

	Interfaces:

	Nested Types:
		ItemGridSelectionEntry/Data

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x70
		Has Default: False

	Field: ActionKeyParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x78
		Has Default: False

	Field: ActionKeyText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x80
		Has Default: False

	Field: AmountText
		Type: TMPro.TextMeshProUGUI
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BrokenParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x90
		Has Default: False

	Field: ItemIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x98
		Has Default: False

	Field: IconBackground
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: BackgroundSprite
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: SelectedIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: UpgradeIcon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xB8
		Has Default: False

	Field: HoverColor
		Type: UnityEngine.Color32
		Offset in Defining Type: 0xC0
		Has Default: False

	Field: DefaultColor
		Type: UnityEngine.Color32
		Offset in Defining Type: 0xC4
		Has Default: False

	Field: EntryId
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0xC8
		Has Default: False

	Field: SyncedEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xCC
		Has Default: False

	Field: Stacks
		Type: System.Int32
		Offset in Defining Type: 0xD4
		Has Default: False

	Field: MaxStacks
		Type: System.Int32
		Offset in Defining Type: 0xD8
		Has Default: False

	Field: BloodPotionParent
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0xE0
		Has Default: False

	Field: BloodPotionImage
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0xE8
		Has Default: False

	Field: BloodPotionText
		Type: LocalizedText
		Offset in Defining Type: 0xF0
		Has Default: False

	Field: IconBackgroundSprite_Default
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0xF8
		Has Default: False

	Field: IconBackgroundSprite_Equipped
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x100
		Has Default: False

	Method: RefreshData:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x023FDE70
		Ram Offset 0x1823ff070
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entry
			Type: ItemGridSelectionEntry
			Default Value: 
		Parameter 1:
			Name: data
			Type: ItemGridSelectionEntry/Data
			Default Value: 
		Parameter 2:
			Name: controllerType
			Type: ProjectM.ControllerType
			Default Value: 
		Parameter 3:
			Name: parent
			Type: ProjectM.UI.GridSelectionGroup`2<ItemGridSelectionEntry, ItemGridSelectionEntry/Data>
			Default Value: 
		Parameter 4:
			Name: showActionBarKey
			Type: System.Boolean
			Default Value: 
	Method: CreateInventorySlotDatas:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x023FD6C0
		Ram Offset 0x1823fe8c0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: output
			Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
			Default Value: 
	Method: CreateSpawnedUnitsSlotDatas:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x023FDA70
		Ram Offset 0x1823fec70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: station
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: output
			Type: System.Collections.Generic.List`1<ItemGridSelectionEntry/Data>
			Default Value: 
	Method: CreateInventorySlotData:
		Accessibility: Assembly
		Return Type: ItemGridSelectionEntry/Data
		File Offset 0x023FD030
		Ram Offset 0x1823fe230
		Virtual Method Slot: 65535

		Parameter 0:
			Name: inventoryEntry
			Type: ProjectM.InventoryBuffer
			Default Value: 
		Parameter 1:
			Name: restrictedType
			Type: ProjectM.PrefabGUID
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 3:
			Name: inventoryOwner
			Type: Unity.Entities.Entity
			Default Value: 
	Method: CreateSpawnedUnitSlotData:
		Accessibility: Assembly
		Return Type: ItemGridSelectionEntry/Data
		File Offset 0x023FD930
		Ram Offset 0x1823feb30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: outputItem
			Type: ProjectM.RecipeOutputBuffer
			Default Value: 
		Parameter 1:
			Name: syncedEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5E540
		Ram Offset 0x181a5f740
		Virtual Method Slot: 65535
