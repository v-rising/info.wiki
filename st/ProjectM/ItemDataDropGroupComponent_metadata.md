Type: ProjectM.ItemDataDropGroupComponent:
	Base Class: 
		ProjectM.ItemDataBaseComponent

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.ItemDataDropGroupComponent/ItemDataDropItemEntry
		ProjectM.ItemDataDropGroupComponent/ItemDataDropUnitEntry
		ProjectM.ItemDataDropGroupComponent/ItemDataDropGroupEntry

	Field: Items
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupComponent/ItemDataDropItemEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Units
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupComponent/ItemDataDropUnitEntry>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Groups
		Type: System.Collections.Generic.List`1<ProjectM.ItemDataDropGroupComponent/ItemDataDropGroupEntry>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConvertedToAsset
		Type: ProjectM.ItemDataDropGroupAsset
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ADA7D0
		Ram Offset 0x184adb3d0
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
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 7

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
