Type: ProjectM.TargetAoEComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MinTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MaxTime
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxRandomTimeAdded
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseRandomOffset
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RandomOffsetMin
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: RandomOffsetRadius
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: ThrowArcHeight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ThrowMaxHeightDiff
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MapCollisionRadius
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FindValidPositionFromMax
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03700120
		Ram Offset 0x183701320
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
		File Offset 0x03700300
		Ram Offset 0x183701500
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x03700380
		Ram Offset 0x183701580
		Virtual Method Slot: 65535
