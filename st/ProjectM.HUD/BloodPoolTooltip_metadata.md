Type: ProjectM.UI.BloodPoolTooltip:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Field: BloodBuffsThresholds
		Type: System.Single[]
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Label_BloodPool
		Type: LocalizedText
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Label_BloodQuality
		Type: LocalizedText
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Label_BloodType
		Type: LocalizedText
		Offset in Defining Type: 0x48
		Has Default: False

	Field: Image_BloodType
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x50
		Has Default: False

	Field: Image_BloodQualitySlider
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x58
		Has Default: False

	Field: TierList
		Type: System.Collections.Generic.List`1<LocalizedText>
		Offset in Defining Type: 0x60
		Has Default: False

	Field: BloodTypeBonusList
		Type: System.Collections.Generic.List`1<ProjectM.UI.BloodTypeBonus>
		Offset in Defining Type: 0x68
		Has Default: False

	Field: _GameDataSystem
		Type: ProjectM.GameDataSystem
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _PrefabCollectionSystem
		Type: ProjectM.PrefabCollectionSystem
		Offset in Defining Type: 0x78
		Has Default: False

	Field: _EntityManager
		Type: Unity.Entities.EntityManager
		Offset in Defining Type: 0x80
		Has Default: False

	Field: _CanvasRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x88
		Has Default: False

	Field: BloodQualityAnimationSpeed
		Type: System.Single
		Offset in Defining Type: 0x90
		Has Default: False

	Field: _BloodQuality
		Type: System.Single
		Offset in Defining Type: 0x94
		Has Default: False

	Method: InitializeTooltip:
		Accessibility: Assembly
		Return Type: System.Void
		File Offset 0x007358C0
		Ram Offset 0x1807364c0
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
	Method: OnEnable:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00735A20
		Ram Offset 0x180736620
		Virtual Method Slot: 65535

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
		File Offset 0x00735740
		Ram Offset 0x180736340
		Virtual Method Slot: 65535

		Parameter 0:
			Name: gameObject
			Type: UnityEngine.GameObject
			Default Value: 
	Method: SetTooltip:
		Accessibility: Public
		Return Type: System.Boolean
		File Offset 0x00735BA0
		Ram Offset 0x1807367a0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: position
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: bloodBuffInfo
			Type: ProjectM.UI.BloodBuffInfo
			Default Value: 
	Method: GetTierText:
		Accessibility: Private
		Return Type: System.String
		File Offset 0x00735810
		Ram Offset 0x180736410
		Virtual Method Slot: 65535

		Parameter 0:
			Name: tier
			Type: System.Int32
			Default Value: 
	Method: SetTooltipPosition:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x00735A30
		Ram Offset 0x180736630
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
		File Offset 0x00736680
		Ram Offset 0x180737280
		Virtual Method Slot: 65535
