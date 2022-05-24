Type: ProjectM.Hybrid.HybridModelLocomotionComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Field: Animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x18
		Has Default: False

	Field: UnitLocomotionSupport
		Type: System.Boolean
		Offset in Defining Type: 0x20
		Has Default: False

	Field: StrafeSupport
		Type: System.Boolean
		Offset in Defining Type: 0x21
		Has Default: False

	Field: InCombatSupport
		Type: System.Boolean
		Offset in Defining Type: 0x22
		Has Default: False

	Field: RunSpeedMultiplier
		Type: System.Single
		Offset in Defining Type: 0x24
		Has Default: False

	Field: QuadrupedSecondaryAnimationHandler
		Type: ProjectM.QuadrupedSecondaryAnimationHandler
		Offset in Defining Type: 0x28
		Has Default: False

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04AC7720
		Ram Offset 0x184ac8320
		Virtual Method Slot: 65535

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AC7420
		Ram Offset 0x184ac8020
		Virtual Method Slot: 4

		Parameter 0:
			Name: world
			Type: Unity.Entities.World
			Default Value: 
		Parameter 1:
			Name: prefabLookupMap
			Type: Unity.Collections.NativeHashMap`2<ProjectM.PrefabGUID, Unity.Entities.Entity>
			Default Value: 
		Parameter 2:
			Name: hybridEntity
			Type: Unity.Entities.Entity
			Default Value: 
	Method: HasContentErrors:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04AC77C0
		Ram Offset 0x184ac83c0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x04AC78C0
		Ram Offset 0x184ac84c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AC7910
		Ram Offset 0x184ac8510
		Virtual Method Slot: 65535
