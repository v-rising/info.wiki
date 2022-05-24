Type: ProjectM.ModifyRotationComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Type
		Type: ProjectM.RotationModificationType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Value
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UseZeroAsDefaultForCurveRotation
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ActiveTimeline
		Type: ProjectM.MinMaxValue
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: ForcedDirectionType
		Type: ProjectM.TargetDirectionType
		Offset in Defining Type: 0x34
		Has Default: False

	Field: SnapToDirectionOnSpawn
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OffsetRotation
		Type: Unity.Mathematics.float3
		Offset in Defining Type: 0x3C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C7120
		Ram Offset 0x1835c8320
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
		File Offset 0x035C7330
		Ram Offset 0x1835c8530
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035C73B0
		Ram Offset 0x1835c85b0
		Virtual Method Slot: 65535
