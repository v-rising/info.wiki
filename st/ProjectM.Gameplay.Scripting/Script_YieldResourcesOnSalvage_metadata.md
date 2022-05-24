Type: ProjectM.Script_YieldResourcesOnSalvage:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor
		ProjectM.Script_YieldResourcesOnSalvage/Server
		ProjectM.Script_YieldResourcesOnSalvage/Client

	Field: SalvageHits
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False

	Field: YieldResources
		Type: ProjectM.Script_YieldResourcesOnSalvage/YieldResourceOnSalvageArray_Editor
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ImpactMapping
		Type: ProjectM.ImpactEffectsMappingAsset
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D45DA0
		Ram Offset 0x180d469a0
		Virtual Method Slot: 7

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
		File Offset 0x00D460A0
		Ram Offset 0x180d46ca0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: ProjectM.Shared.IChunkSummaryDataSource.FillTree:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00D46100
		Ram Offset 0x180d46d00
		Virtual Method Slot: 8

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
