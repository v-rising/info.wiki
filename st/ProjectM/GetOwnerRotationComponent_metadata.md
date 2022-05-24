Type: ProjectM.GetOwnerRotationComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.GetOwnerRotationComponent/GetRotationSource

	Field: OnlyOnSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.GetRotationType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RotationSource
		Type: ProjectM.GetOwnerRotationComponent/GetRotationSource
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OffsetDegreesClockwise
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: InverseRotation
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x019976F0
		Ram Offset 0x1819982f0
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6820
		Ram Offset 0x180fe7420
		Virtual Method Slot: 65535
