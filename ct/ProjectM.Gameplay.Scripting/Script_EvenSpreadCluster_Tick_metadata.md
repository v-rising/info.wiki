Type: ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_EvenSpreadCluster_Tick/Server

	Field: InitialEntries
		Type: System.Collections.Generic.List`1<ProjectM.PrefabGuidComponent>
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

	Field: RotationPerTick
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: IndividualRandom
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: UseAimDirection
		Type: System.Boolean
		Offset in Defining Type: 0x31
		Has Default: False

	Field: AlwaysMaxRange
		Type: System.Boolean
		Offset in Defining Type: 0x32
		Has Default: False

	Field: UseAIReturnPosAsOrigo
		Type: System.Boolean
		Offset in Defining Type: 0x33
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02510B00
		Ram Offset 0x182511d00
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
		File Offset 0x02510CE0
		Ram Offset 0x182511ee0
		Virtual Method Slot: 65535
