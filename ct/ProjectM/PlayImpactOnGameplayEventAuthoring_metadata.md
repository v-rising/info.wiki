Type: ProjectM.PlayImpactOnGameplayEventAuthoring:
	Base Class: 
		ProjectM.OnGameplayEventAuthoring

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity

	Field: Conditional
		Type: ProjectM.GameplayConditionGroupData_Editor_Parent
		Offset in Defining Type: 0x30
		Has Default: False

	Field: PrimarySequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x38
		Has Default: False

	Field: ImpactMapping
		Type: ProjectM.ImpactEffectsMappingAsset
		Offset in Defining Type: 0x40
		Has Default: False

	Field: SequenceRotationSource
		Type: ProjectM.PlaySequenceOnGameplayEventTarget
		Offset in Defining Type: 0x48
		Has Default: False

	Field: SkipMaterialSequence
		Type: System.Boolean
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Scale
		Type: System.Single
		Offset in Defining Type: 0x50
		Has Default: False

	Field: RandomRotationOffset
		Type: System.Boolean
		Offset in Defining Type: 0x54
		Has Default: False

	Field: RotationOffsetEuler
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x58
		Has Default: False

	Field: RotationOffsetEulerMin
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x64
		Has Default: False

	Field: RotationOffsetEulerMax
		Type: UnityEngine.Vector3
		Offset in Defining Type: 0x70
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x025AE8E0
		Ram Offset 0x1825afae0
		Virtual Method Slot: 9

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
		File Offset 0x025AEB40
		Ram Offset 0x1825afd40
		Virtual Method Slot: 65535
