Type: ProjectM.Unit_StatsSettings_Asset:
	Base Class: 
		UnityEngine.ScriptableObject

	Interfaces:
		ProjectM.IConvertAsset

	Field: statsEditorData
		Type: System.Collections.Generic.List`1<ProjectM.Unit_StatsSettings_EditorData>
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _Guid
		Type: System.String
		Offset in Defining Type: 0x20
		Has Default: False

	Method: get_PrefabGuid:
		Accessibility: Public
		Return Type: ProjectM.PrefabGUID
		File Offset 0x024432A0
		Ram Offset 0x1824444a0
		Virtual Method Slot: 65535

	Method: Convert:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027E0920
		Ram Offset 0x1827e1b20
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
		File Offset 0x027E0CB0
		Ram Offset 0x1827e1eb0
		Virtual Method Slot: 65535
