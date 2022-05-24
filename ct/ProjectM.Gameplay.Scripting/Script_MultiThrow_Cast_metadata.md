Type: ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_MultiThrow_Cast/Server

	Field: ThrowComponent
		Type: ProjectM.PrefabGuidComponent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Count
		Type: System.Int32
		Offset in Defining Type: 0x20
		Has Default: False

	Field: MinRange
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: MaxRange
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: OffsetAngle
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: RandomAngle
		Type: System.Single
		Offset in Defining Type: 0x30
		Has Default: False

	Field: IndividualRandom
		Type: System.Boolean
		Offset in Defining Type: 0x34
		Has Default: False

	Field: UseAimDirection
		Type: System.Boolean
		Offset in Defining Type: 0x35
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x025126B0
		Ram Offset 0x1825138b0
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
		File Offset 0x025127F0
		Ram Offset 0x1825139f0
		Virtual Method Slot: 65535
