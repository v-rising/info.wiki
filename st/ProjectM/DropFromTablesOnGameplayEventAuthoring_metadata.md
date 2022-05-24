Type: ProjectM.DropFromTablesOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.Shared.IChunkSummaryDataSource

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DropAt
		Type: ProjectM.DropAtLocation
		Offset in Defining Type: 0x38
		Has Default: False

	Field: DropTrigger
		Type: ProjectM.DropTriggerType
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: DropTableAssets
		Type: System.Collections.Generic.List`1<ProjectM.DropTableDataAsset>
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D5520
		Ram Offset 0x1849d6120
		Virtual Method Slot: 9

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
	Method: FillTree:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D58C0
		Ram Offset 0x1849d64c0
		Virtual Method Slot: 10

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
