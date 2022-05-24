Type: ProjectM.ItemDataDropGroupAsset:
	Base Class: 
		ProjectM.ItemDataBaseAsset

	Interfaces:
		ProjectM.IConvertAsset
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry
		ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry
		ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry
		ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupUI

	Field: UIInfo
		Type: ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupUI
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Items
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Units
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Groups
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SharedGroups
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ConvertedFromComponent
		Type: ProjectM.ItemDataDropGroupComponent
		Offset in Defining Type: 0x40
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x48
		Has Default: False

	Method: get_GuidHash:
		Accessibility: Public
		Return Type: System.Int32
		File Offset 0x04ADA7A0
		Ram Offset 0x184adb3a0
		Virtual Method Slot: 65535

	Method: GetPrefabGUID:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x04ADA7A0
		Ram Offset 0x184adb3a0
		Virtual Method Slot: 65535

	Method: GetAllItems:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropItemEntry>
		File Offset 0x04ADA300
		Ram Offset 0x184adaf00
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkedGroups
			Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>
			Default Value: 
	Method: GetAllUnits:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropUnitEntry>
		File Offset 0x04ADA550
		Ram Offset 0x184adb150
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkedGroups
			Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>
			Default Value: 
	Method: GetAllGroups:
		Accessibility: Public
		Return Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset/ItemDataDropGroupEntry>
		File Offset 0x04ADA0B0
		Ram Offset 0x184adacb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: checkedGroups
			Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupAsset>
			Default Value: 
	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AD97E0
		Ram Offset 0x184ada3e0
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 5

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x007345B0
		Ram Offset 0x1807351b0
		Virtual Method Slot: 65535
