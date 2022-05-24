Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres
		ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/Server

	Field: Spheres
		Type: ProjectM.Gameplay.Scripting.Script_StealthBush_Environment/EnvironmentSpheres
		Offset in Defining Type: 0x18
		Has Default: False

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02514DC0
		Ram Offset 0x182515fc0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02514B80
		Ram Offset 0x182515d80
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
		File Offset 0x025150E0
		Ram Offset 0x1825162e0
		Virtual Method Slot: 65535
