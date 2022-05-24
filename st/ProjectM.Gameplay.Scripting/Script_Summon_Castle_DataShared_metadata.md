Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle_DataShared:
	Base Class: 
		System.ValueType

	Interfaces:
		Unity.Entities.IComponentData

	Field: GlobalCastleManagerPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x0
		Has Default: False

	Field: PlacementCheckPrefab
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x4
		Has Default: False

	Field: InputType
		Type: ProjectM.PrefabGUID
		Offset in Defining Type: 0x8
		Has Default: False

	Field: SummonCastleSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0xC
		Has Default: False

	Field: FailSummonCastleSequence
		Type: ProjectM.SequenceGUID
		Offset in Defining Type: 0x10
		Has Default: False

	Field: SpellSequenceState
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x14
		Has Default: False

	Field: SpellSequenceState2
		Type: ProjectM.SequenceState
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: CastleAlreadyClaimedKey
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x24
		Has Default: False

	Field: NotCloseEnoughKey
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x34
		Has Default: False

	Field: CastleAlreadySummonedKey
		Type: ProjectM.AssetGuid
		Offset in Defining Type: 0x44
		Has Default: False

	Field: SummonCastleSuccess
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False
