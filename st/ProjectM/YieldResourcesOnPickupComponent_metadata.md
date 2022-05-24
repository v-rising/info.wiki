Type: ProjectM.YieldResourcesOnPickupComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.Shared.IChunkSummaryDataSource

	Nested Types:
		ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor

	Field: YieldResources
		Type: ProjectM.YieldResourcesOnPickupComponent/YieldResourceOnDamageTakenArray_Editor
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A74A20
		Ram Offset 0x184a75620
		Virtual Method Slot: 4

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
		File Offset 0x04A74C30
		Ram Offset 0x184a75830
		Virtual Method Slot: 5

		Parameter 0:
			Name: summary
			Type: ProjectM.Shared.ChunkSummaryBuilder
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
