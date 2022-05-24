Type: ProjectM.InteractableComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Nested Types:
		ProjectM.InteractableComponent/InteractableAbilitiesArray
		ProjectM.InteractableComponent/<>c

	Field: InteractAbilities
		Type: ProjectM.InteractableComponent/InteractableAbilitiesArray
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Importance
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UseInteractAbilityName
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: IgnoreLineOfSight
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: IgnoreBlockInteract
		Type: System.Boolean
		Offset in Defining Type: 0x26
		Has Default: False

	Field: BlockBuildingMovement
		Type: System.Boolean
		Offset in Defining Type: 0x27
		Has Default: False

	Field: BlockBuildingDisassemble
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: InteractionActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CurrentTargetSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: InteractEndSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02966700
		Ram Offset 0x182967900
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
		File Offset 0x02966E10
		Ram Offset 0x182968010
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02966F30
		Ram Offset 0x182968130
		Virtual Method Slot: 65535
