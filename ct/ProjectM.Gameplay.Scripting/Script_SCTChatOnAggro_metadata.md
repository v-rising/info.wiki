Type: ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SCTChatOnAggro/Client

	Field: AlertEntries
		Type: ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[]
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AggroEntries
		Type: ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[]
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AggroDroppedEntries
		Type: ProjectM.Gameplay.Scripting.SCTChatOnAggro_Entry[]
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SCTType
		Type: ProjectM.UI.SCT_Type
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Cooldown
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02513370
		Ram Offset 0x182514570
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
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02513670
		Ram Offset 0x182514870
		Virtual Method Slot: 65535
