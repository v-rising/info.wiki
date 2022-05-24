Type: ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Server
		ProjectM.Gameplay.Scripting.Script_AbilityChargeBuff/Client

	Field: ChargeAbilityGroup
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AbilitySlot
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: ConsumeWhenInterrupted
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ResetOnAnyAbilityUseForSlot
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: WeaponChargeAbilityPriority
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ChargedSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Field: ActiveSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3A830
		Ram Offset 0x180d3b430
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
		File Offset 0x00D3A9A0
		Ram Offset 0x180d3b5a0
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D3AA20
		Ram Offset 0x180d3b620
		Virtual Method Slot: 65535
