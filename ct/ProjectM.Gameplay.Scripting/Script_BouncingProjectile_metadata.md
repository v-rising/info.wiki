Type: ProjectM.Gameplay.Scripting.Script_BouncingProjectile:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BouncingProjectile/BounceTarget
		ProjectM.Gameplay.Scripting.Script_BouncingProjectile/BounceTargetSorter
		ProjectM.Gameplay.Scripting.Script_BouncingProjectile/Server

	Field: Settings
		Type: ProjectM.Gameplay.Scripting.BouncingProjectileData_Editor
		Offset in Defining Type: 0x18
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0250ED10
		Ram Offset 0x18250ff10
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
		File Offset 0x0250EEF0
		Ram Offset 0x1825100f0
		Virtual Method Slot: 65535
