Type: ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Server
		ProjectM.Gameplay.Scripting.Script_BloodAltar_TrackVBloodUnit/Client

	Field: RemoveEffectDistance
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RemoveBuffDistance
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: Sequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x20
		Has Default: False

	Field: InCombatBuff
		Type: ProjectM.WeakAssetReference`1<ProjectM.BuffComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3B7B0
		Ram Offset 0x180d3c3b0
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
		File Offset 0x00D3B920
		Ram Offset 0x180d3c520
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3B9A0
		Ram Offset 0x180d3c5a0
		Virtual Method Slot: 65535
