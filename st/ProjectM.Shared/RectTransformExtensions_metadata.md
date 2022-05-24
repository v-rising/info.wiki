Type: ProjectM.UI.RectTransformExtensions:
	Base Class: 
		System.Object

	Interfaces:

	Method: SetAnchor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120DFE0
		Ram Offset 0x18120ebe0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: align
			Type: ProjectM.UI.AnchorPreset
			Default Value: 
		Parameter 2:
			Name: offsetX
			Type: System.Single
			Default Value: 0
		Parameter 3:
			Name: offsetY
			Type: System.Single
			Default Value: 0
	Method: SetPivot:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x0120E2B0
		Ram Offset 0x18120eeb0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: source
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: preset
			Type: ProjectM.UI.PivotPresets
			Default Value: 
	Method: GetAnchoredPosition:
		Accessibility: Public
		Return Type: UnityEngine.Vector3
		File Offset 0x0120DB10
		Ram Offset 0x18120e710
		Virtual Method Slot: 65535

		Parameter 0:
			Name: rect
			Type: UnityEngine.RectTransform
			Default Value: 
		Parameter 1:
			Name: align
			Type: ProjectM.UI.AnchorPreset
			Default Value: 