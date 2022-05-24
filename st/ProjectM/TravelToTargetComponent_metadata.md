Type: ProjectM.TravelToTargetComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Offset
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OffsetType
		Type: ProjectM.TravelToTargetOffsetType
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: FetchLocationFirstFrame
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: YOffset
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: TravelSpeedBasedOnDistance
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: UseVisualOffset
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04782710
		Ram Offset 0x184783310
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
		File Offset 0x04782950
		Ram Offset 0x184783550
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
