Type: ProjectM.Hybrid.UseHybridModelComponent:
	Base Class: 
		ProjectM.StunlockBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Nested Types:
		ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray
		ProjectM.Hybrid.UseHybridModelComponent/HybridPreview
		ProjectM.Hybrid.UseHybridModelComponent/<>c

	Field: ModelPath
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: HybridModels
		Type: ProjectM.Hybrid.UseHybridModelComponent/HybridModelTransformComponentArray
		Offset in Defining Type: 0x20
		Has Default: False

	Field: UseSkinColorCollection
		Type: System.Boolean
		Offset in Defining Type: 0x28
		Has Default: False

	Field: SkinColorCollection
		Type: ProjectM.NPCServantSkinColorCollection
		Offset in Defining Type: 0x30
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6830
		Ram Offset 0x180fe7430
		Virtual Method Slot: 6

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
	Method: GetRequiredNetworked:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6E20
		Ram Offset 0x180fe7a20
		Virtual Method Slot: 5

		Parameter 0:
			Name: syncedCollection
			Type: ProjectM.SyncedCollection
			Default Value: 
	Method: get_TestGroups:
		Accessibility: Public
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x000CA8F0
		Ram Offset 0x1800cb4f0
		Virtual Method Slot: 7

	Method: Test:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE6FB0
		Ram Offset 0x180fe7bb0
		Virtual Method Slot: 8

		Parameter 0:
			Name: context
			Type: ProjectM.ContentTesting.TestContext`1<UnityEngine.GameObject>
			Default Value: 
		Parameter 1:
			Name: outIssues
			Type: System.Collections.Generic.List`1<ProjectM.ContentTesting.ContentIssue>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00FE7250
		Ram Offset 0x180fe7e50
		Virtual Method Slot: 65535
