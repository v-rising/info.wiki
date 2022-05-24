Type: ProjectM.Door:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: OpenState
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: LastOpenState
		Type: System.Nullable`1<System.Boolean>
		Offset in Defining Type: 0x1
		Has Default: False

	Field: OpenEntityLeft
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x4
		Has Default: False

	Field: OpenEntityRight
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ClosedEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x14
		Has Default: False

	Field: OpenLeftDoor
		Type: System.Boolean
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: AutoCloseTime
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AgeSinceOpened
		Type: System.Double
		Offset in Defining Type: 0x28
		Has Default: False

	Field: DenyManualCloseDoor
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: OpenLeftDoorSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CloseLeftDoorSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x38
		Has Default: False

	Field: OpenRightDoorSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: CloseRightDoorSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SkipNextSequence
		Type: System.Boolean
		Offset in Defining Type: 0x44
		Has Default: False

	Field: LastSequenceEntity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x48
		Has Default: False

	Field: CanBeOpenedByServant
		Type: System.Boolean
		Offset in Defining Type: 0x50
		Has Default: False
