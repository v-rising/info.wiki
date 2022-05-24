Type: ProjectM.WoundedComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: HealthFactor
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: WoundedTriggerSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: WoundedSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x28
		Has Default: False

	Field: WoundedKnockbackResistance
		Type: ProjectM.KnockbackResistanceCategory
		Offset in Defining Type: 0x30
		Has Default: False

	Field: TriggerKnockbackOnWounded
		Type: System.Boolean
		Offset in Defining Type: 0x38
		Has Default: False

	Field: KnockbackPowerAsset
		Type: ProjectM.KnockbackPowerAsset
		Offset in Defining Type: 0x40
		Has Default: False

	Field: KnockbackDuration
		Type: System.Single
		Offset in Defining Type: 0x48
		Has Default: False

	Field: KnockbackRange
		Type: System.Single
		Offset in Defining Type: 0x4C
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04A73050
		Ram Offset 0x184a73c50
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0072EE30
		Ram Offset 0x18072fa30
		Virtual Method Slot: 65535
