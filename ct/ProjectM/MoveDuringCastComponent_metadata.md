Type: ProjectM.MoveDuringCastComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: MoveType
		Type: ProjectM.AbilityMoveType
		Offset in Defining Type: 0x18
		Has Default: False

	Field: ExcludePostCastDuration
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: UseManualDuration
		Type: System.Boolean
		Offset in Defining Type: 0x1D
		Has Default: False

	Field: ManualDuration
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ForceMovementLength
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: CurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: CurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ModelOffsetCurveX
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x40
		Has Default: False

	Field: ModelOffsetCurveY
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ModelOffsetCurveZ
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x50
		Has Default: False

	Field: ForceMoveType
		Type: ProjectM.ForceMoveDuringCastType
		Offset in Defining Type: 0x58
		Has Default: False

	Field: OnlyForceMoveIfAnyMoveInput
		Type: System.Boolean
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: IgnoreMovementImpair
		Type: System.Boolean
		Offset in Defining Type: 0x5D
		Has Default: False

	Field: IgnoreMovementSpeedChanges
		Type: System.Boolean
		Offset in Defining Type: 0x5E
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x035D5000
		Ram Offset 0x1835d6200
		Virtual Method Slot: 4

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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01DC3840
		Ram Offset 0x181dc4a40
		Virtual Method Slot: 65535
