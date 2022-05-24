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
		File Offset 0x00D44A50
		Ram Offset 0x180d45650
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D44810
		Ram Offset 0x180d45410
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
		File Offset 0x00D44D70
		Ram Offset 0x180d45970
		Virtual Method Slot: 65535
