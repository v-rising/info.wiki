Type: ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_TriggerCooldownOnSpawn/Server

	Field: FetchAbilityBaseCooldown
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: CustomCooldown
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: TriggerAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02515720
		Ram Offset 0x182516920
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
		File Offset 0x0250FAD0
		Ram Offset 0x182510cd0
		Virtual Method Slot: 65535
