Type: ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring:
	Base Class: 
		ProjectM.Scripting.GameplayScriptBehaviour

	Interfaces:

	Nested Types:
		ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres

	Field: Debuff
		Type: ProjectM.WeakAssetReference`1<ProjectM.BuffComponent>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Spheres
		Type: ProjectM.Gameplay.Scripting.RadialZone_EnvironmentAuthoring/EnvironmentSpheres
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AdditionalRadius
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: RemoveOnExit
		Type: System.Boolean
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: OnlyApplyIfNoBuffAdded
		Type: System.Boolean
		Offset in Defining Type: 0x2D
		Has Default: False

	Field: EffectSequence
		Type: ProjectM.Sequencer.SequenceField
		Offset in Defining Type: 0x30
		Has Default: False

	Method: OnDrawGizmosSelected:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x028F9B60
		Ram Offset 0x1828fad60
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x028F9830
		Ram Offset 0x1828faa30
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
		File Offset 0x028F9F40
		Ram Offset 0x1828fb140
		Virtual Method Slot: 65535
