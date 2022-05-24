Type: ProjectM.Bonfire:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: IsActive
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Strength
		Type: System.Single
		Offset in Defining Type: 0x4
		Has Default: False

	Field: InputItem
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: BurnTime
		Type: System.Single
		Offset in Defining Type: 0xC
		Has Default: False

	Field: TimeToGetToFullStrength
		Type: System.Single
		Offset in Defining Type: 0x10
		Has Default: False

	Field: TimeToGetToZeroStrength
		Type: System.Single
		Offset in Defining Type: 0x14
		Has Default: False

	Field: StartScale
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: EndScale
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ActiveSequenceGuid
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ActiveSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x24
		Has Default: False
