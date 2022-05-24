Type: ProjectM.ItemDataComponent:
	Base Class: 
		ProjectM.ItemDataBaseComponent

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.IEditorIcon

	Nested Types:
		ProjectM.ItemDataComponent/RepairCost

	Field: MaxStacks
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Name
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: DescriptionBuilder
		Type: ProjectM.UI.LocalizedStringBuilder
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DropItem
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ItemType
		Type: ProjectM.ItemType
		Offset in Defining Type: 0x48
		Has Default: False

	Field: DropItemArcPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.PrefabGuidComponent>
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SoulBound
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RemoveOnConsume
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: IsComplexItem
		Type: System.Boolean
		Offset in Defining Type: 0x5A
		Has Default: False

	Field: ItemCategory
		Type: System.Int64
		Offset in Defining Type: 0x60
		Has Default: False

	Field: SilverValue
		Type: System.Single
		Offset in Defining Type: 0x68
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD92C0
		Ram Offset 0x184ad9ec0
		Virtual Method Slot: 6

		Parameter 0:
			Name: entity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 1:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 2:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: GetIcon:
		Accessibility: Public
		Return Type: UnityEngine.Texture
		File Offset 0x04AD9730
		Ram Offset 0x184ada330
		Virtual Method Slot: 7

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD97C0
		Ram Offset 0x184ada3c0
		Virtual Method Slot: 65535
