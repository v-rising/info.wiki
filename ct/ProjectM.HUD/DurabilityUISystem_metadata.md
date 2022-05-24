Type: ProjectM.UI.DurabilityUISystem:
	Base Class: 
		Unity.Entities.SystemBase

	Interfaces:

	Field: _DurabilityParent
		Type: ProjectM.UI.DurabilityParent
		Offset in Defining Type: 0x18
		Has Default: False

	Field: _DurabilityDatas
		Type: System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data>
		Offset in Defining Type: 0x20
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x28
		Has Default: False

	Field: _UIDataSystem
		Type: ProjectM.UI.UIDataSystem
		Offset in Defining Type: 0x30
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x38
		Has Default: False

	Method: OnCreate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B7DDE0
		Ram Offset 0x182b7efe0
		Virtual Method Slot: 5

	Method: OnUpdate:
		Accessibility: Family
		Return Type: System.Void
		File Offset 0x02B7DEB0
		Ram Offset 0x182b7f0b0
		Virtual Method Slot: 13

	Method: TrySetupDurability:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02B7E730
		Ram Offset 0x182b7f930
		Virtual Method Slot: 65535

		Parameter 0:
			Name: durabilityParent
			Type: ProjectM.UI.DurabilityParent
			Default Value: 
		Parameter 1:
			Name: durabilityInfo
			Type: System.Nullable`1<ProjectM.UI.DurabilityInfo>
			Default Value: 
		Parameter 2:
			Name: damagedSprite
			Type: UnityEngine.Sprite
			Default Value: 
		Parameter 3:
			Name: durabilityDatas
			Type: System.Collections.Generic.List`1<DurabilityGridSelectionEntry/Data>
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02B7E8B0
		Ram Offset 0x182b7fab0
		Virtual Method Slot: 65535

	Method: OnCreateForCompiler:
		Accessibility: FamORAssem
		Return Type: System.Void
		File Offset 0x00C75EE0
		Ram Offset 0x180c770e0
		Virtual Method Slot: 4
