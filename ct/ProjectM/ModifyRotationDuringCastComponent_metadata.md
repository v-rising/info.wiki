Type: ProjectM.ModifyRotationDuringCastComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: SnapToAimOnCast
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CastRotationData
		Type: ProjectM.ModifyRotation
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: PostCastRotationData
		Type: ProjectM.ModifyRotation
		Offset in Defining Type: 0x60
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C73C0
		Ram Offset 0x1835c85c0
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
		File Offset 0x035C74E0
		Ram Offset 0x1835c86e0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C7540
		Ram Offset 0x1835c8740
		Virtual Method Slot: 65535
