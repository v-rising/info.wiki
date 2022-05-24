Type: ProjectM.AbilityIsCastingState:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Character
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Ability
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: LastFrameState
		Type: ProjectM.AbilityCastingState
		Offset in Defining Type: 0x10
		Has Default: False

	Field: ThisFrameState
		Type: ProjectM.AbilityCastingState
		Offset in Defining Type: 0x14
		Has Default: False

	Field: StartCastCounter
		Type: System.Int32
		Offset in Defining Type: 0x18
		Has Default: False
