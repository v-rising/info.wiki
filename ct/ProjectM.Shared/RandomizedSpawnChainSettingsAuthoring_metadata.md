Type: ProjectM.RandomizedSpawnChainSettingsAuthoring:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Nested Types:
		ProjectM.RandomizedSpawnChainSettingsAuthoring/Chain
		ProjectM.RandomizedSpawnChainSettingsAuthoring/ChainGroup

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x18
		Has Default: False

	Field: Groups
		Type: System.Collections.Generic.List`1<ProjectM.RandomizedSpawnChainSettingsAuthoring/ChainGroup>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: EditorPreview
		Type: ProjectM.WeakAssetReference`1<ProjectM.SpawnChainAuthoring>
		Offset in Defining Type: 0x28
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x01DFC470
		Ram Offset 0x181dfd670
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02BD1670
		Ram Offset 0x182bd2870
		Virtual Method Slot: 4

		Parameter 0:
			Name: dstManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: conversionSystem
			Type: GameObjectConversionSystem
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01365130
		Ram Offset 0x181366330
		Virtual Method Slot: 65535
