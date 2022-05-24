Type: ProjectM.Gameplay.Scripting.Script_RotateOverTime:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_RotateOverTime/Shared
		ProjectM.Gameplay.Scripting.Script_RotateOverTime/Server
		ProjectM.Gameplay.Scripting.Script_RotateOverTime/Client

	Field: Target
		Type: ProjectM.Gameplay.Scripting.RotationTarget
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Type
		Type: ProjectM.Gameplay.Scripting.RotationType
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: RotationAngle
		Type: System.Single
		Offset in Defining Type: 0x20
		Has Default: False

	Field: RotationCurve
		Type: ProjectM.CurveReference
		Offset in Defining Type: 0x24
		Has Default: False

	Field: UseCustomDuration
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: CustomDuration
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00D42F80
		Ram Offset 0x180d43b80
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D42DC0
		Ram Offset 0x180d439c0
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
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
