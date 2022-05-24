Type: ProjectM.DashComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Speed
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UseMinMaxRange
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Range
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: StopOnHit
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2F6B0
		Ram Offset 0x182d308b0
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
		File Offset 0x02D2F880
		Ram Offset 0x182d30a80
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02D2F900
		Ram Offset 0x182d30b00
		Virtual Method Slot: 65535
