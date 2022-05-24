Type: ScreenEdgeIconEntry:
	Base Class: 
		StunShared.UI.UIEntry

	Interfaces:

	Nested Types:
		ScreenEdgeIconEntry/Data

	Field: CanvasGroup
		Type: UnityEngine.CanvasGroup
		Offset in Defining Type: 0x30
		Has Default: False

	Field: Icon
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x38
		Has Default: False

	Field: Text
		Type: TMPro.TMP_Text
		Offset in Defining Type: 0x40
		Has Default: False

	Field: Arrow
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x48
		Has Default: False

	Field: ArrowRect
		Type: UnityEngine.UI.Image
		Offset in Defining Type: 0x50
		Has Default: False

	Field: DegreeAdjust
		Type: System.Single
		Offset in Defining Type: 0x58
		Has Default: False

	Field: LK_Distance
		Type: StunLocalization.LocalizationKey
		Offset in Defining Type: 0x5C
		Has Default: False

	Field: _LS
		Type: StunLocalization.LocalizedString
		Offset in Defining Type: 0x70
		Has Default: False

	Field: _ParentRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x98
		Has Default: False

	Method: get_ParentRect:
		Accessibility: Public
		Return Type: UnityEngine.RectTransform
		File Offset 0x02750DD0
		Ram Offset 0x182751fd0
		Virtual Method Slot: 65535

	Method: Awake:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x02750330
		Ram Offset 0x182751530
		Virtual Method Slot: 65535

	Method: SetData:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02750350
		Ram Offset 0x182751550
		Virtual Method Slot: 65535

		Parameter 0:
			Name: data
			Type: ScreenEdgeIconEntry/Data
			Default Value: 
		Parameter 1:
			Name: iconData
			Type: ProjectM.ScreenEdgeIconDataComponent
			Default Value: 
		Parameter 2:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
	Method: SetData_old:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x02750B70
		Ram Offset 0x182751d70
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPosition
			Type: Unity.Mathematics.float3
			Default Value: 
		Parameter 1:
			Name: scaleFactor
			Type: System.Single
			Default Value: 
		Parameter 2:
			Name: someBool
			Type: System.Boolean
			Default Value: 
	Method: WorldToScreenSpace:
		Accessibility: Private
		Return Type: UnityEngine.Vector3
		File Offset 0x02750C90
		Ram Offset 0x182751e90
		Virtual Method Slot: 65535

		Parameter 0:
			Name: worldPos
			Type: UnityEngine.Vector3
			Default Value: 
		Parameter 1:
			Name: camera
			Type: UnityEngine.Camera
			Default Value: 
		Parameter 2:
			Name: area
			Type: UnityEngine.RectTransform
			Default Value: 
	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A60D10
		Ram Offset 0x181a61f10
		Virtual Method Slot: 65535
