Type: ProjectM.UI.CharacterHUDComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:
		Unity.Entities.IConvertGameObjectToEntity
		ProjectM.ContentTesting.IGameObjectContentTest

	Field: Prefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.UI.CharacterHUDEntry>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: BloodPrefab
		Type: ProjectM.WeakAssetReference`1<ProjectM.UI.CharacterHUDEntry>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: PrefabPath
		Type: System.String
		Offset in Defining Type: 0x28
		Has Default: False

	Field: BloodPrefabPath
		Type: System.String
		Offset in Defining Type: 0x30
		Has Default: False

	Field: HUDHeight
		Type: System.Single
		Offset in Defining Type: 0x38
		Has Default: False

	Field: LocalizedName
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x3C
		Has Default: False

	Field: LocalizedDesc
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x4C
		Has Default: False

	Field: Icon
		Type: UnityEngine.Sprite
		Offset in Defining Type: 0x60
		Has Default: False

	Field: CacheFlag
		Type: ProjectM.HUDShowFlag
		Offset in Defining Type: 0x68
		Has Default: False

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0270E440
		Ram Offset 0x18270f640
		Virtual Method Slot: 4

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
	Method: ProjectM.ContentTesting.IGameObjectContentTest.get_TestGroups:
		Accessibility: Private
		Return Type: ProjectM.ContentTesting.TestGroupFlags
		File Offset 0x014D35E0
		Ram Offset 0x1814d47e0
		Virtual Method Slot: 5

	Method: ProjectM.ContentTesting.IGameObjectContentTest.Test:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x0270E4A0
		Ram Offset 0x18270f6a0
		Virtual Method Slot: 6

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
		File Offset 0x0270E540
		Ram Offset 0x18270f740
		Virtual Method Slot: 65535
