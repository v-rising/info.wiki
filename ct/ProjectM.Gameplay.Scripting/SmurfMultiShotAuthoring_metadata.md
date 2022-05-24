Type: ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.SmurfMultiShotAuthoring/Server

	Field: ProjectileComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: PrefabForPlacementRules
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x28
		Has Default: False

	Field: Angle
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x0251BD50
		Ram Offset 0x18251cf50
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
		File Offset 0x0251BE10
		Ram Offset 0x18251d010
		Virtual Method Slot: 65535
