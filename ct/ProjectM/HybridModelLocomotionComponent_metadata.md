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
		File Offset 0x02956F20
		Ram Offset 0x182958120
		Virtual Method Slot: 65535

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02956C20
		Ram Offset 0x182957e20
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
		File Offset 0x02956FC0
		Ram Offset 0x1829581c0
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x029570C0
		Ram Offset 0x1829582c0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02957110
		Ram Offset 0x182958310
		Virtual Method Slot: 65535
