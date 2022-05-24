Type: ProjectM.UI.TooltipManagerComponent:
	Base Class: 
		UnityEngine.MonoBehaviour

	Interfaces:

	Nested Types:
		ProjectM.UI.TooltipManagerComponent/TooltipData

	Static Field: CurrentTooltipData
		Type: System.Nullable`1<ProjectM.UI.TooltipManagerComponent/TooltipData>
		Offset in Defining Type: 0x0
		Has Default: False

	Field: TooltipText
		Type: LocalizedText
		Offset in Defining Type: 0x18
		Has Default: False

	Field: TooltipRect
		Type: UnityEngine.RectTransform
		Offset in Defining Type: 0x20
		Has Default: False

	Field: SizeFitter
		Type: UnityEngine.UI.ContentSizeFitter
		Offset in Defining Type: 0x28
		Has Default: False

	Method: SetTooltip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D8260
		Ram Offset 0x1827d9460
		Virtual Method Slot: 65535

		Parameter 0:
			Name: textKey
			Type: StunLocalization.LocalizationKey
			Default Value: 
		Parameter 1:
			Name: screenPosition
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: pivot
			Type: ProjectM.UI.PivotPresets
			Default Value: 
		Parameter 3:
			Name: maxWidth
			Type: System.Nullable`1<System.Single>
			Default Value: 
	Method: SetTooltip:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x027D80B0
		Ram Offset 0x1827d92b0
		Virtual Method Slot: 65535

		Parameter 0:
			Name: text
			Type: System.String
			Default Value: 
		Parameter 1:
			Name: screenPosition
			Type: UnityEngine.Vector2
			Default Value: 
		Parameter 2:
			Name: pivot
			Type: ProjectM.UI.PivotPresets
			Default Value: 
		Parameter 3:
			Name: maxWidth
			Type: System.Nullable`1<System.Single>
			Default Value: 
	Method: Update:
		Accessibility: Private
		Return Type: System.Void
		File Offset 0x027D8420
		Ram Offset 0x1827d9620
		Virtual Method Slot: 65535

	Method: .ctor:
		Accessibility: Public
		Return Type: System.Void
		File Offset 0x01A5DD20
		Ram Offset 0x181a5ef20
		Virtual Method Slot: 65535
