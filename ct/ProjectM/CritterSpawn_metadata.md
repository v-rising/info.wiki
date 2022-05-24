Type: ProjectM.OldCritter.CritterSpawn:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.OldCritter.CritterSpawn/Hashes

	Field: DistanceMultiplier
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MovementRadius
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: EscapeSpeedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AngleFactor
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DistanceFactor
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x30
		Has Default: False

	Field: SteeringFactorCurve
		Type: UnityEngine.AnimationCurve
		Offset in Defining Type: 0x38
		Has Default: False

	Field: SteeringFactor
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: AvoidThreshold
		Type: System.Single
		Offset in Defining Type: 0x44
		Has Default: False

	Field: OutOfBoundsCallFrequency
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: MinDistanceToGoalPoint
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: LODCollider
		Type: ProjectM.CritterLODCollider
		Offset in Defining Type: 0x50
		Has Default: False

	Field: _IsSpawned
		Type: System.Boolean
		Offset in Defining Type: 0x58
		Has Default: False

	Field: _WantToEscape
		Type: System.Boolean
		Offset in Defining Type: 0x59
		Has Default: False

	Field: _HasEscaped
		Type: System.Boolean
		Offset in Defining Type: 0x5A
		Has Default: False

	Field: _Critters
		Type: ProjectM.Critter[]
		Offset in Defining Type: 0x60
		Has Default: False

	Field: _SelfPosition
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _CritterPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _OriginalCritterPositions
		Type: UnityEngine.Vector3[]
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _OriginalMovementSpeed
		Type: System.Single[]
		Offset in Defining Type: 0x88
		Has Default: False

	Field: _OriginalRotationSpeed
		Type: System.Single[]
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _OriginalCritterRotations
		Type: UnityEngine.Quaternion[]
		Offset in Defining Type: 0x98
		Has Default: False

	Method: Reset:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADB150
		Ram Offset 0x182adc350
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADAAD0
		Ram Offset 0x182adbcd0
		Virtual Method Slot: 65535

	Method: OnTriggerEnter:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADB060
		Ram Offset 0x182adc260
		Virtual Method Slot: 65535

		Parameter 0:
			Name: collider
			Type: UnityEngine.Collider
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADB560
		Ram Offset 0x182adc760
		Virtual Method Slot: 65535

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02ADAF60
		Ram Offset 0x182adc160
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02ADC8E0
		Ram Offset 0x182addae0
		Virtual Method Slot: 65535
