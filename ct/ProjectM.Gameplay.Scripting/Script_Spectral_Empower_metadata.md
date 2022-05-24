Type: ProjectM.Gameplay.Scripting.Script_Spectral_Empower:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Server
		ProjectM.Gameplay.Scripting.Script_Spectral_Empower/Client

	Field: EmpowerSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x18
		Has Default: False

	Field: KnockbackPowerAsset
		Type: ProjectM.KnockbackPowerAsset
		Offset in Defining Type: 0x20
		Has Default: False

	Field: KnockbackDuration
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: KnockbackRange
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: DamageBonus
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02514560
		Ram Offset 0x182515760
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
		File Offset 0x02514790
		Ram Offset 0x182515990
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
