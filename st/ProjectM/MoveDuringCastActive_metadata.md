Type: ProjectM.MoveDuringCastActive:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Ability
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Character
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: InitialRotation
		Type: Unity.Mathematics.quaternion
		Offset in Defining Type: 0x10
		Has Default: False

	Field: CanMoveModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x20
		Has Default: False
