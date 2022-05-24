Type: ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_ProjectileSpread_Channel/Server

	Field: ProjectileComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: Angle
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: CurveReference
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x28
		Has Default: False

	Field: UseCustomDuration
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: CustomDuration
		Type: System.Single
		Offset in Defining Type: 0x34
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D42810
		Ram Offset 0x180d43410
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
		File Offset 0x00D42300
		Ram Offset 0x180d42f00
		Virtual Method Slot: 65535
