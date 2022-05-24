Type: ProjectM.JumpFromCliffsTravelBuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Height
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxSearchAngle
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: LengthPerHeightCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x20
		Has Default: False

	Field: LengthPerSpeedCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x41C
		Has Default: False

	Field: TimePerHeightCurve
		Type: ProjectM.CurveData
		Offset in Defining Type: 0x818
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243B580
		Ram Offset 0x18243c780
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
		File Offset 0x0243B850
		Ram Offset 0x18243ca50
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0243B8E0
		Ram Offset 0x18243cae0
		Virtual Method Slot: 65535
