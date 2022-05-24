Type: ProjectM.CanFlyComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: FlyingHeight
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: VerticalSpeed
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: VerticalAcceleration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: HeightAboveObstacle
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ProximitySpeedModifier
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B8310
		Ram Offset 0x1827b9510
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
		File Offset 0x027B8440
		Ram Offset 0x1827b9640
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027B84A0
		Ram Offset 0x1827b96a0
		Virtual Method Slot: 65535
