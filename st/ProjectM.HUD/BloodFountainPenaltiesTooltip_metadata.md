Type: ProjectM.UI.BloodFountainPenaltiesTooltip:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: TooltipPrefab
		Type: ProjectM.UI.BloodFountainPenaltiesTooltip
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Name
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: FloorPenaltyList
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry>
		Offset in Defining Type: 0x40
		Has Default: False

	Field: FountainPenaltyList
		Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry>
		Offset in Defining Type: 0x48
		Has Default: False

	Field: LKey_Floors
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x50
		Has Default: False

	Field: LKey_Fountains
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x60
		Has Default: False

	Field: TextColor_Dark
		Type: UnityEngine.Color
		Offset in Defining Type: 0x70
		Has Default: False

	Field: TextColor_Normal
		Type: UnityEngine.Color
		Offset in Defining Type: 0x80
		Has Default: False

	Field: TextColor_Highlighted
		Type: UnityEngine.Color
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0xA0
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0xA8
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0xB0
		Has Default: False

	Field: _CanvasRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0xB8
		Has Default: False

	Method: InitializeTooltip:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00733740
		Ram Offset 0x180734340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
		Parameter 3:
			Name: additionalTooltipSetting
			Type: ProjectM.UI.AdditionalTooltipSetting
			Default Value: 
	Method: SetPrivateData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733740
		Ram Offset 0x180734340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: entityManager
			Type: Unity.Entities.EntityManager
			Default Value: 
		Parameter 1:
			Name: gameDataSystem
			Type: ProjectM.GameDataSystem
			Default Value: 
		Parameter 2:
			Name: prefabCollectionSystem
			Type: ProjectM.PrefabCollectionSystem
			Default Value: 
	Method: SetAnchor:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00733860
		Ram Offset 0x180734460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: anchorPreset
			Type: ProjectM.UI.AnchorPreset
			Default Value: 
	Method: SetPivot:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x00733EB0
		Ram Offset 0x180734ab0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: pivotPresets
			Type: ProjectM.UI.PivotPresets
			Default Value: 
	Method: FindMainParent:
		Accessibility: Private
		Return Type: UnityEngine.RectTransform
		File Offset 0x00733670
		Ram Offset 0x180734270
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetTooltip:
		Accessibility: Assembly
		Return Type: System.Boolean
		File Offset 0x007343C0
		Ram Offset 0x180734fc0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: floorPenalties
			Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
			Default Value: 
		Parameter 2:
			Name: floorIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: fountainPenalties
			Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
			Default Value: 
		Parameter 4:
			Name: fountainIndex
			Type: System.Int32
			Default Value: 
	Method: SetData:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733890
		Ram Offset 0x180734490
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: floorPenalties
			Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
			Default Value: 
		Parameter 2:
			Name: floorIndex
			Type: System.Int32
			Default Value: 
		Parameter 3:
			Name: fountainPenalties
			Type: System.Collections.Generic.List`1<ProjectM.UI.TooltipPenaltyEntry/Data>
			Default Value: 
		Parameter 4:
			Name: fountainIndex
			Type: System.Int32
			Default Value: 
	Method: SetTooltipPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00733EE0
		Ram Offset 0x180734ae0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
	Method: DisableTooltip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x00733650
		Ram Offset 0x180734250
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x005D8820
		Ram Offset 0x1805d9420
		Virtual Method Slot: 65535
