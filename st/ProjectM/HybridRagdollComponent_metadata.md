Type: ProjectM.HybridRagdollComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		ProjectM.Hybrid.IHybridComponent
		ProjectM.ContentTesting.IGameObjectContentTest
		ProjectM.ContentTesting.IAbstractObjectContentTest

	Field: Animator
		Type: UnityEngine.Animator
		Offset in Defining Type: 0x18
		Has Default: False

	Field: RagdollDriver
		Type: ProjectM.RagdollDriverComponent
		Offset in Defining Type: 0x20
		Has Default: False

	Field: BoneTransforms
		Type: UnityEngine.Transform[]
		Offset in Defining Type: 0x28
		Has Default: False

	Method: AddComponent:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x04ACABE0
		Ram Offset 0x184acb7e0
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
		File Offset 0x04ACADA0
		Ram Offset 0x184acb9a0
		Virtual Method Slot: 65535

	Method: ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 5

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x000C8930
		Ram Offset 0x1800c9530
		Virtual Method Slot: 6

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: IsParentFor:
		Accessibility: Private
		Return Type: System.Boolean
		File Offset 0x04ACAFC0
		Ram Offset 0x184acbbc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: parent
			Type: UnityEngine.Transform
			Default Value: 
		Parameter 1:
			Name: transform
			Type: UnityEngine.Transform
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D5830
		Ram Offset 0x1805d6430
		Virtual Method Slot: 65535
