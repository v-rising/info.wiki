Type: ProjectM.DoorComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: OpenDoorLeft
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x18
		Has Default: False

	Field: OpenDoorRight
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ClosedDoor
		Type: UnityEngine.GameObject
		Offset in Defining Type: 0x28
		Has Default: False

	Field: AutoCloseTime
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: DenyManualCloseDoor
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CanBeOpenedByServant
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Field: OpenLeftDoorSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CloseLeftDoorSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x40
		Has Default: False

	Field: OpenRightDoorSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CloseRightDoorSequenceField
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x50
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D4DF0
		Ram Offset 0x1849d59f0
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
		File Offset 0x049D51E0
		Ram Offset 0x1849d5de0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x049D5240
		Ram Offset 0x1849d5e40
		Virtual Method Slot: 65535
