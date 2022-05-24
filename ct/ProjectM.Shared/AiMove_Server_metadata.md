Type: ProjectM.AiMove_Server:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: TargetPosition
		Type: Unity.Mathematics.float2
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TargetEntity_Ability
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: TargetEntity_Movement
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CircleCurveInRange
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CircleCurveOutOfRange
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinDistance
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: GoalDistanceInner
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: GoalDistanceOuter
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CircleChangeDirectionFrequencyMin
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CircleChangeDirectionFrequencyMax
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: NextCircleDirectionChangeTime
		Type: System.Double
		Offset in Defining Type: 0x40
		Has Default: False

	Field: TargettingMode
		Type: ProjectM.AiTargettingMode
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MovePattern
		Type: ProjectM.AiMovePattern
		Offset in Defining Type: 0x49
		Has Default: False

	Field: SeekOutwards
		Type: System.Boolean
		Offset in Defining Type: 0x4A
		Has Default: False

	Field: CircleClockwise
		Type: System.Boolean
		Offset in Defining Type: 0x4B
		Has Default: False

	Field: FreezeRotationWhenStationary
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: CircleLookAtTarget
		Type: System.Boolean
		Offset in Defining Type: 0x4D
		Has Default: False

	Field: IsSeekingGoalPosition
		Type: System.Boolean
		Offset in Defining Type: 0x4E
		Has Default: False

	Method: UpdateCircleDirectionAndDistance:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027AC390
		Ram Offset 0x1827ad590
		Virtual Method Slot: 65535

		Parameter 0:
			Name: elapsedTime
			Type: System.Double
			Default Value: 
		Parameter 1:
			Name: random
			Type: Unity.Mathematics.Random
			Default Value: 