Type: ProjectM.CritterAuthoring:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: EscapeSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Lifetime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EscapeSpeed
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RotationSpeed
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnAggroDuration
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: TurnToEscapeDuration
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FadeOutTime
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Field: IdleAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OnAggroAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: EscapeAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x40
		Has Default: False

	Field: EscapesByFlying
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: IsTame
		Type: System.Boolean
		Offset in Defining Type: 0x45
		Has Default: False

	Field: CanBeSteppedOn
		Type: System.Boolean
		Offset in Defining Type: 0x46
		Has Default: False

	Field: SteppedOnSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x48
		Has Default: False

	Field: StepCollisionSphereRadius
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: SteppedOnSequenceDuration
		Type: System.Single
		Offset in Defining Type: 0x54
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04B78900
		Ram Offset 0x184b79500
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
		File Offset 0x04B78AC0
		Ram Offset 0x184b796c0
		Virtual Method Slot: 65535
