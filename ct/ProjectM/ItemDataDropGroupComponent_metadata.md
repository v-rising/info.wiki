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
		File Offset 0x02969FD0
		Ram Offset 0x18296b1d0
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
		File Offset 0x00C74690
		Ram Offset 0x180c75890
		Virtual Method Slot: 7

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01CB0660
		Ram Offset 0x181cb1860
		Virtual Method Slot: 65535
