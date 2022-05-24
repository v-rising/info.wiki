Type: ProjectM.ProjectileComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: CurveXLoops
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CurveXScale
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: TravelToMouseCursor
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: TravelToMouseCursorLengthOffset
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: OverrideLifetime
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: RecalculateLifetimeBasedOnTarget
		Type: System.Boolean
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SetRotationEveryFrame
		Type: System.Boolean
		Offset in Defining Type: 0x49
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01204CD0
		Ram Offset 0x1812058d0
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
		File Offset 0x01204F60
		Ram Offset 0x181205b60
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01205030
		Ram Offset 0x181205c30
		Virtual Method Slot: 65535
