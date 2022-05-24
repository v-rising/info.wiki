Type: ProjectM.Gameplay.Scripting.Script_SuperShield:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SuperShield/Server

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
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
	Method: FilterEntity:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00D451E0
		Ram Offset 0x180d45de0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: game
			Type: ProjectM.Scripting.ServerGameManager
			Default Value: 
		Parameter 1:
			Name: selfEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 2:
			Name: otherEntity
			Type: Unity.Entities.Entity
			Default Value: 
		Parameter 3:
			Name: filter
			Type: ProjectM.Scripting.HitFilter
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
