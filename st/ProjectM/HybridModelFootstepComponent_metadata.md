Type: ProjectM.Hybrid.HybridModelFootstepComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent

	Nested Types:
		ProjectM.Hybrid.HybridModelFootstepComponent/FootstepEntry

	Field: _World
		Type: Unity.Entities.World
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Entity
		Type: Unity.Entities.Entity
		Offset in Defining Type: 0x20
		Has Default: False

	Field: FootstepCooldown
		Type: System.Single
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _LastFootstepTime
		Type: System.Single
		Offset in Defining Type: 0x2C
		Has Default: False

	Field: OverrideCharFootstep
		Type: System.Boolean
		Offset in Defining Type: 0x30
		Has Default: False

	Field: FootstepEvents
		Type: ProjectM.Hybrid.HybridModelFootstepComponent/FootstepEntry[]
		Offset in Defining Type: 0x38
		Has Default: False

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AC7180
		Ram Offset 0x184ac7d80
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
	Method: OnFootstep:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04AC7230
		Ram Offset 0x184ac7e30
		Virtual Method Slot: 65535

		Parameter 0:
			Name: index
			Type: System.Int32
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
