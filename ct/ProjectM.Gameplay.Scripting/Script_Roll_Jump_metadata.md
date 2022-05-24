Type: ProjectM.Gameplay.Scripting.Script_Roll_Jump:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_Roll_Jump/Server

	Field: InputIsPressed
		Type: System.Boolean
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TriggerAbility
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025130D0
		Ram Offset 0x1825142d0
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
