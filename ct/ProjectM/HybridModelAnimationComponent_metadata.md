Type: ProjectM.Hybrid.HybridModelAnimationComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Static Field: LogNewAnimations
		Type: System.Boolean
		Offset in Defining Type: 0x0
		Has Default: False

	Field: Animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x18
		Has Default: False

	Field: AnimationCollection
		Type: ProjectM.AnimationCollection
		Offset in Defining Type: 0x20
		Has Default: False

	Field: AnimationListeners
		Type: System.Collections.Generic.List`1<ProjectM.Hybrid.HybridModelAnimationListenerComponent>
		Offset in Defining Type: 0x28
		Has Default: False

	Field: ToggleableCloths
		Type: System.Collections.Generic.List`1<MagicaCloth.BaseCloth>
		Offset in Defining Type: 0x30
		Has Default: False

	Field: EndStance
		Type: System.Int32
		Offset in Defining Type: 0x38
		Has Default: False

	Field: MountedSpineIK
		Type: System.Boolean
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: MountedLeftArmIK
		Type: System.Boolean
		Offset in Defining Type: 0x3D
		Has Default: False

	Field: MountedRightArmIK
		Type: System.Boolean
		Offset in Defining Type: 0x3E
		Has Default: False

	Field: LockDominantFootOnExit
		Type: System.Boolean
		Offset in Defining Type: 0x3F
		Has Default: False

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x029546F0
		Ram Offset 0x1829558f0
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
		File Offset 0x02954980
		Ram Offset 0x182955b80
		Virtual Method Slot: 65535

	Method: Reset:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02954AE0
		Ram Offset 0x182955ce0
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02954B30
		Ram Offset 0x182955d30
		Virtual Method Slot: 65535
