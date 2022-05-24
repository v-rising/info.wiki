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
		File Offset 0x049DB700
		Ram Offset 0x1849dc300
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
		File Offset 0x049DB9D0
		Ram Offset 0x1849dc5d0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049DBA60
		Ram Offset 0x1849dc660
		Virtual Method Slot: 65535
