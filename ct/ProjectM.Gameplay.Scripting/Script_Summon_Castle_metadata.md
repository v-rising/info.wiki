Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Summon_Castle/Server
		ProjectM.Gameplay.Scripting.Script_Summon_Castle/Client
		ProjectM.Gameplay.Scripting.Script_Summon_Castle/CastleManagerUtility

	Field: GlobalCastleManagerPrefab
		Type: ProjectM.GlobalCastleManagerAuthoring
		Offset in Defining Type: 0x18
		Has Default: False

	Field: InputType
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PlacementCheckPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ConvertOutputs
		Type: ProjectM.Gameplay.Scripting.Script_Summon_Castle_Entry_Editor[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CastleAlreadyClaimedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x38
		Has Default: False

	Field: CastleAlreadySummonedKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x48
		Has Default: False

	Field: NotCloseEnoughKey
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x58
		Has Default: False

	Field: SummonCastleSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x68
		Has Default: False

	Field: FailSummonCastleSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02515150
		Ram Offset 0x182516350
		Virtual Method Slot: 7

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
		File Offset 0x025153D0
		Ram Offset 0x1825165d0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
