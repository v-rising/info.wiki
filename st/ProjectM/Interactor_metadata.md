Type: ProjectM.Interactor:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: Radius
		Type: System.Single
		Offset in Defining Type: 0x0
		Has Default: False

	Field: MouseAimRadius
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: Target
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x8
		Has Default: False

	Field: UseInteractAbilityName
		Type: System.Boolean
		Offset in Defining Type: 0x10
		Has Default: False

	Field: PreviousTarget
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x14
		Has Default: False

	Field: TargetNetworkId
		Type: ProjectM.Network.NetworkId
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: InteractAbilityGuid
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x24
		Has Default: False

	Field: TargetSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x28
		Has Default: False

	Field: TargetSequence
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x2C
		Has Default: False
