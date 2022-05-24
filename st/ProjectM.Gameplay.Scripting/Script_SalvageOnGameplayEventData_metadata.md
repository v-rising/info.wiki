Type: ProjectM.Script_SalvageOnGameplayEventData:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: SalvageEventId
		Type: ProjectM.GameplayEventId
		Offset in Defining Type: 0x0
		Has Default: False

	Field: ImpactMapping
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: ImpactDefaultSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: ScreenshakeSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x10
		Has Default: False
