Type: ProjectM.RotateTowardsAimDirectionDuringCastComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: ExcludePostCastDuration
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UseManualDuration
		Type: System.Boolean
		Offset in Defining Type: 0x19
		Has Default: False

	Field: ManualDuration
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Curve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AllowTargetRotationChangeDuringCast
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Clockwise
		Type: ProjectM.RotateDirectionType
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: MinDegrees
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxDegrees
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A0CDE0
		Ram Offset 0x184a0d9e0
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
		File Offset 0x04A0CEF0
		Ram Offset 0x184a0daf0
		Virtual Method Slot: 65535
