Type: ProjectM.Gameplay.Scripting.Script_BloodBuff_Satiated:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.Script_BloodBuff_Satiated/Server

	Field: BloodQualityThreshold
		Type: System.Single
		Offset in Defining Type: 0x18
		Has Default: False

	Field: DrainReductionFactor
		Type: System.Single
		Offset in Defining Type: 0x1C
		Has Default: False

	Field: ModificationId
		Type: ProjectM.ModificationId
		Offset in Defining Type: 0x20
		Has Default: False

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x00D3D010
		Ram Offset 0x180d3dc10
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
		File Offset 0x00D3D080
		Ram Offset 0x180d3dc80
		Virtual Method Slot: 65535
