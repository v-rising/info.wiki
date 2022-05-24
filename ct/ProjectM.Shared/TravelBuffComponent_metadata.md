Type: ProjectM.TravelBuffComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Duration
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ScaleDuration
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: MinDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: HeightCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: Height
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: MaxHeightDiff
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ExtraDistanceAllowed
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: GetStartPositionFromBuffTarget
		Type: System.Boolean
		Offset in Defining Type: 0x40
		Has Default: False

	Field: StopAtHighCollision
		Type: System.Boolean
		Offset in Defining Type: 0x41
		Has Default: False

	Field: IgnoreAllCollision
		Type: System.Boolean
		Offset in Defining Type: 0x42
		Has Default: False

	Field: DenyLowerHeight
		Type: System.Boolean
		Offset in Defining Type: 0x43
		Has Default: False

	Field: TravelTargetMode
		Type: ProjectM.TravelTargetMode
		Offset in Defining Type: 0x44
		Has Default: False

	Field: TargetRangeOffset
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: RandomOffsetRadius
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Field: ManuallySetupInCode
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RotationMode
		Type: ProjectM.MovementCurveRotationMode
		Offset in Defining Type: 0x5C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D9800
		Ram Offset 0x1827daa00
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
		File Offset 0x027D99F0
		Ram Offset 0x1827dabf0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D9A80
		Ram Offset 0x1827dac80
		Virtual Method Slot: 65535
