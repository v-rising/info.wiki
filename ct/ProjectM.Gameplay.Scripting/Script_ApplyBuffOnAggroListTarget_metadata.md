Type: ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_ApplyBuffOnAggroListTarget/Server

	Field: BuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: MaxDistance
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RandomTarget
		Type: System.Boolean
		Offset in Defining Type: 0x24
		Has Default: False

	Field: ExcludeBuffTarget
		Type: System.Boolean
		Offset in Defining Type: 0x25
		Has Default: False

	Field: LowPrioBuffPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OnFailGameplayEventId
		Type: ProjectM.GameplayEventId_Editor
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250B620
		Ram Offset 0x18250c820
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
		File Offset 0x0250B750
		Ram Offset 0x18250c950
		Virtual Method Slot: 65535
