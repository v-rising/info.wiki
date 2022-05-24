Type: ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_SpawnThrowFromBuff/Server

	Field: ClusterPrefab
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: OffsetAngle
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: RandomAngle
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: IndividualRandom
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: AlwaysMaxRange
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02514380
		Ram Offset 0x182515580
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
		File Offset 0x0250FCD0
		Ram Offset 0x182510ed0
		Virtual Method Slot: 65535
